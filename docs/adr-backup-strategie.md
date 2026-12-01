# ADR: Backup-Strategie — Litestream + Tigris

**Status:** Entschieden (2026-04-22)
**Beteiligte:** Entwickler (KN)

## Kontext

Der Olivalle-Webshop läuft live auf fly.io. Die SQLite-DB
(`/data/olivalle.db`, WAL-Modus) liegt auf einem persistenten fly-Volume.
fly macht automatisch Volume-Snapshots, aber:
- nur 5 Tage Retention
- Snapshots einer WAL-SQLite können inkonsistent sein
- kein dokumentierter Restore-Prozess, nie getestet

Bei Volume-Verlust oder Korruption sind alle Bestellungen, Kundendaten
und Rabattcodes weg. Nicht akzeptabel für einen Live-Shop.

## Evaluierte Optionen

| Option | Methode | Ziel-Storage | RPO | Kosten |
|---|---|---|---|---|
| (a) Litestream + Tigris | Kontinuierliche WAL-Replikation | Tigris (fly, EU-Multi-Region) | Sekunden | 0 CHF (Free Tier) |
| (b) Täglicher sqlite3 .backup + Upload | Cron + Shell-Skript | Cloudflare R2 | 24h | 0 CHF |
| (c) GitHub Action via fly ssh | Scheduled extern | Cloudflare R2 | 24h | 0 CHF |
| (d) Nur fly-Snapshots (Status quo) | — | fly intern | Tage | 0 CHF |

## Entscheidung

**(a) Litestream mit Tigris-Bucket, Location `eur` (Multi-Region: Amsterdam + Frankfurt).**

### Entscheidungsfindung

1. **RPO in Sekunden statt Tagen:** Jede Olivalle-Bestellung ist CHF 8–50.
   Tagesverlust = reale Umsatzeinbussen + Vertrauensschaden. Litestream
   repliziert praktisch verlustfrei.
2. **DSG-konform:** Tigris-Location `eur` hält die Daten ausschliesslich in
   der EU (Amsterdam + Frankfurt, zwei Kopien). Konsistent mit dem
   Brevo-ADR (Frankreich).
3. **Gratis bei dieser Grösse:** DB ~10 MB, Tigris Free Tier 10 GB.
4. **Integriert in fly-Ökosystem:** Ein Account, ein Billing, ein CLI.
5. **Automatischer Restore beim Container-Start:** Im Katastrophenfall
   zieht `entrypoint.sh` den Backup automatisch — kein manueller Eingriff.

### Verworfene Alternativen

- **(b)/(c)** RPO zu hoch für Live-Shop mit echten Zahlungen
- **(d)** 5-Tage-Retention und WAL-Inkonsistenz sind genau die Risiken,
  die Issue #110 adressieren will

## Konsequenzen

- Neue Dateien: `Dockerfile` erweitert, `litestream.yml`, `entrypoint.sh`
- Neue fly-Secrets: `LITESTREAM_ACCESS_KEY_ID`, `LITESTREAM_SECRET_ACCESS_KEY`,
  `HEALTHCHECKS_URL` (manuell via `fly secrets set`, konsistent zur
  Projekt-Konvention)
- Neues Runbook: `docs/runbook-restore.md`
- Monitoring: Healthchecks.io-Heartbeat alle 10 Min
- Jährlicher manueller Restore-Test (Kalendereintrag)

### Risiken & Folge-Issues

- **Tigris-Ausfall bei gleichzeitigem fly-Ausfall**: Same-Provider-Risiko
  bewusst akzeptiert. Migration nach Cloudflare R2 wäre nur eine
  `litestream.yml`-Änderung, keine App-Änderung.
- **Key-Rotation**: Tigris-Keys haben kein Ablaufdatum. Bei Entwickler-
  Wechsel manuell rotieren und Runbook aktualisieren.

---

## Nachtrag 2026-04-22: Heartbeat-Strategie & `min_machines_running`

**Kontext:** Issue [#116](https://github.com/konstantinniedermann/olivalle-webshop/issues/116). Nach Inbetriebnahme (#110) zeigte sich, dass der Heartbeat-Loop in `entrypoint.sh` mit dem Container stirbt, wenn fly die Machine nach ~5 Min Idle via `auto_stop_machines = 'stop'` anhält. Dadurch drohten false-positive Alerts bei ruhigen Phasen — speziell nachts und an Tagen ohne Besucher.

**Entscheidung:** `min_machines_running = 1` in `fly.toml`. fly lässt mindestens 1 Machine durchgängig laufen; Auto-Stop bleibt formal aktiv, greift aber nicht. Heartbeat-Loop pingt dadurch 24/7, Healthchecks.io-Konfig (Period 10 Min, Grace 5 Min) bleibt unverändert.

**Verworfene Alternativen:**
- **Grace-Period hochsetzen** (z.B. auf 4–24 h): deckt realistische "Tage ohne Besucher" nicht ab.
- **Externer Cron (GitHub Action) prüft Tigris-Snapshot-Alter**: mehr Komplexität, neue Secrets, neuer Failure-Mode — für den erwartbaren Kostengewinn (~CHF 1.40/Mt) nicht lohnend.
- **Passive Überwachung, nur Admin-Dashboard**: kein Push-Alert bei echtem Ausfall — inakzeptabel.

**Kosten:** Geschätzt ~CHF 0.30/Mt vorher → ~CHF 1.75/Mt nachher, Delta ~CHF 1.40/Mt (~CHF 17/Jahr). Siehe Spec `docs/superpowers/specs/2026-04-22-issue-116-heartbeat-tuning-design.md` für Detailrechnung.

**Konsequenzen:**
- Ein Heartbeat-Alert ist ab 2026-04-22 **ernst zu nehmen** (keine Toleranz mehr durch Machine-Stop). Runbook-Abschnitt "Heartbeat-Alert erhalten" entsprechend aktualisiert.
- Nebeneffekt: Kein Kaltstart-Delay (~3–10 s) für echte Kunden beim ersten Besuch nach Idle.
- Verifikationsfenster: 7 Tage Beobachtung nach Deploy; Issue #116 schliesst erst dann.

---

## Nachtrag 2026-04-22b: Monitoring-Architektur-Umbau (Issue #118)

**Kontext:** Nach Inbetriebnahme von #110 und #116 zeigten sich zwei Probleme am sekundären Heartbeat-Loop in `entrypoint.sh`:

1. **Pfad-Bug:** Loop prüfte `/data/olivalle.db-litestream`, Litestream schreibt aber in `/data/.olivalle.db-litestream` (Dotfile) — kein einziger Ping seit #110 kam an.
2. **Falsche Mess-Semantik:** Loop prüfte einen Zwischenschritt auf dem Server (lokale Litestream-Dateien), nicht das Ergebnis in der Cloud (Tigris-Replikat aktuell?).

**Entscheidung:** Backup-Monitoring migriert in eine **scheduled GitHub Action** (`.github/workflows/backup-check.yml`, 1×/Tag), die via S3-API bei Tigris prüft, ob das neueste Objekt < 24 h alt ist. Bei OK → Ping an Healthchecks.io, sonst silent skip. Grace 25 h alarmiert per E-Mail.

Damit wird das im #116-Nachtrag verworfene Argument ("Komplexität nicht lohnend für CHF 1.40/Mt Kostenersparnis") überholt — **nicht Kosten treiben den Wechsel, sondern Korrektheit**.

**Konsequenzen:**
- Heartbeat-Loop aus `entrypoint.sh` entfernt; Variablen `STATE_DIR` und `HEARTBEAT_URL` weg.
- `HEALTHCHECKS_URL` wandert von fly-Secret nach GitHub Repo-Secret.
- Healthchecks.io-Check `olivalle-litestream-heartbeat` umkonfiguriert: Period `10 min` → `1 day`, Grace `5 min` → `25 h`. Name + Ping-URL bleiben, Historie erhalten.
- Credentials: bestehende `LITESTREAM_*`-Keys werden wiederverwendet (read-only im S3-ListObjectsV2-Kontext).

**Tradeoff:** Bei Tigris-API-Ausfall `silent skip` statt `fail loud` — verhindert false-alarm-Mails bei kurzen Hickups, verzögert aber den Alarm bei mehrtägigem Tigris-Ausfall auf ~48 h. Für Olivalle-Scale akzeptabel.

**Details:** [`docs/superpowers/specs/2026-04-22-issue-118-backup-monitoring-design.md`](https://github.com/konstantinniedermann/olivalle-webshop/blob/main/docs/superpowers/specs/2026-04-22-issue-118-backup-monitoring-design.md)

## Nachtrag 2026-09-27: Backup-Check läuft im gemeinsamen Monitor-Workflow

**Kontext:** Das GitHub-Konto (Plan Free, 2000 Linux-Minuten pro Monat, geteilt mit anderen Repos) war am 27.09. erschöpft. Jeder Lauf eines Workflows kostet mindestens eine abgerechnete Minute, auch wenn er nur wenige Sekunden dauert. Uptime-, TLS- und Backup-Check liefen bis dahin in drei getrennten Workflows, der Uptime-Check alle 10 Minuten.

**Entscheidung:** Die drei Checks laufen in einem Job (`.github/workflows/monitor.yml`) alle 4 h. Jeder Check pingt weiterhin seinen eigenen Healthchecks.io-Check und läuft auch dann, wenn ein anderer fehlschlägt. Eine Reaktion am selben Tag genügt für diesen Shop.

**Konsequenzen:**
- Für den Backup-Check ändert sich nur der Takt: 6 statt 1 Prüfung pro Tag. Schwelle (< 24 h) und Healthchecks.io-Konfiguration (Period `1 day`, Grace `25 h`) bleiben.
- Verbrauch der Monitore höchstens ~180 Minuten pro Monat, statt theoretisch ~4400 bei jedem geplanten 10-Minuten-Lauf.
- Ein externer Probe-Dienst (Issue #130) ist damit nicht nötig.

**Messung (Billing-API tageweise, Jobs auf ganze Minuten aufgerundet, Abweichung 0 %):**
- August 847 abgerechnete Minuten für dieses Repo, davon 772 Uptime-Check, 62 TLS- und Backup-Check, 13 Deploy/Lint/Dependabot. September (bis 27.09.) 268 Minuten.
- Der 10-Minuten-Cron war für 144 Läufe pro Tag geplant. GitHub führte davon 2–51 pro Tag aus, im September konstant 5–9. Der Verbrauch hing damit an einer Drosselung, die weder zugesichert noch steuerbar ist.
- Die Grace-Time des Uptime-Checks stand schon auf 6 h. Der 10-Minuten-Takt brachte also keine schnellere Alarmierung. Trotzdem riss die Drosselung sie: im August 8 Lücken über 6 h (längste 12,4 h).
- Die Jobs selbst dauern 5–12 Sekunden. Zusammengelegt bleibt ein Lauf bei einer abgerechneten Minute.

## Nachtrag 2026-12-01: Grace des Uptime-Checks 8 h → 16 h

**Kontext:** GitHub führt auch den 4-h-Cron von `monitor.yml` nur gedrosselt aus. Bis Oktober lag die längste Lücke zwischen zwei Läufen knapp unter der Alarmgrenze von 12 h (Period 4 h + Grace 8 h). Ab dem 23.11. wurden die Lücken länger: 12,1 h, 12,3 h, 12,5 h, 13,0 h, 14,7 h und 18,2 h. Healthchecks.io meldete vom 23.11. bis 01.12. 7 DOWN-Alarme (6 im November, der siebte am 01.12. nach einer Lücke von über 12 h seit dem letzten Lauf). Alle waren Fehlalarme: Jeder der 190 Läufe seit Oktober war grün, und der Shop war durchgehend erreichbar.

**Entscheidung:** Grace des Checks `olivalle-http-uptime` von 8 h auf 16 h erhöht, Period bleibt 4 h. Ein Alarm kommt damit, wenn 20 h lang kein Ping ankommt.

**Konsequenzen:**
- Die längste bisher gemessene Lücke (18,2 h) liegt unter der neuen Grenze. Zugesichert ist das nicht: Die Drosselung bleibt ausserhalb unserer Kontrolle, und eine noch längere Lücke löst wieder einen Fehlalarm aus.
- Ein echter Ausfall wird später gemeldet, im ungünstigsten Fall nach ~20 h statt nach ~12 h. Das ist akzeptiert, weil das fly-interne Self-Heal Abstürze ohnehin selbst neu startet und eine Reaktion am nächsten Tag für den Shop genügt.
- Keine Änderung am Workflow; die Einstellung liegt nur im Healthchecks.io-Dashboard.
