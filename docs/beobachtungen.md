# Beobachtungen

Posteingang für Befunde, die **kein eigener Vorgang** sind: Dinge, die beim
Arbeiten an etwas anderem auffallen, aber weder in den laufenden Scope gehören
noch für sich genommen ein GitHub-Issue rechtfertigen.

**Warum die Datei existiert:** Sonst gibt es nur zwei Ablagen — „jetzt erledigen"
oder „Issue anlegen". Alles dazwischen wird zwangsläufig zum Issue, und die
Issue-Liste wächst schneller, als sie abgearbeitet wird. Diese Datei ist die
dritte Ablage. Für Olivalle im Maintenance-Modus ist sie der Normalfall: Ein
Befund, der den Produktivbetrieb nicht stört, wird hier notiert und nicht zum
Vorgang gemacht.

## Wie sie benutzt wird

**Eintragen** (Claude, ohne Rückfrage): Ein Befund, der Regel 3 der
übergeordneten `../CLAUDE.md` nicht erfüllt, kommt hier als kurzer Eintrag rein.
Keine Definition of Done, kein Milestone, keine Labels.

Form eines Eintrags:

```markdown
### JJJJ-MM-TT — Titel, der den Befund in einem Satz sagt

**Thema:** Kurzes Stichwort

**Fundort:** Datei, Symbol, Seite — worauf sich der Befund bezieht.

**Beobachtung:** Was auffiel.

**Ursprung:** Woraus der Befund fiel (Issue, Release, Session).

**Einschätzung:** Erste Bewertung — ausdrücklich vorläufig.
```

**Das Thema wird wiederverwendet, nicht erfunden.** Vor dem Schreiben:

```bash
sed -n '/^## Offen/,$p' docs/beobachtungen.md \
  | grep '^\*\*Thema:\*\*' | sort | uniq -c | sort -rn
```

Gibt es das Stichwort schon, wird genau dieses genommen. Beschreibt ein
bestehender Eintrag denselben Befund aus derselben Ursache, wird **dort
ergänzt** statt neu angelegt. Der Zweck ist nicht Ordnung, sondern Sichtbarkeit:
Häufungen sollen beim Eintragen auffallen und nicht erst bei der Auswertung.

**Auswerten** (gemeinsam, in Ruhe): über den Skill `beobachtungen-auswerten`.
Er verifiziert jeden offenen Eintrag am aktuellen Stand des Repos, bevor
entschieden wird — ein Eintrag ist eine Behauptung, kein Befund. Danach bekommt
jeder Eintrag genau einen von fünf Ausgängen:

| Ausgang | Bedeutung |
|---------|-----------|
| **Verworfen** | Die Behauptung trifft nicht zu. Eintrag wandert mit **Gegenbeleg** ins Archiv — der Beleg verhindert, dass derselbe Fund wiederkommt |
| **Abhaken** | Trifft zu, wir tun bewusst nichts. Mit Begründung, und wo sinnvoll mit **Reevaluations-Trigger** („kommt zurück, wenn …") |
| **Mitmachen** | Trivial-Fix, sofort erledigt, eigener Commit |
| **Doku / Regel / Memory** | Erkenntnis ohne Vorgang — ADR, arc42, `CLAUDE.md` oder Memory |
| **Issue** | Erfüllt Regel 3 der `../CLAUDE.md`. Neu, an ein bestehendes angehängt, oder mehrere gebündelt — nur auf ausdrückliche Zustimmung |

**„Abhaken" ist ein vollwertiges Ergebnis und ausdrücklich der Normalfall.** Ein
Eintrag, der monatelang unangetastet bleibt, hat sich damit selbst beantwortet.

**Es gibt keinen automatischen Auslöser.** Wann ausgewertet wird, entscheidet
der Nutzer.

### Bleibt ein Eintrag nach einer Auswertung offen

Dann trägt er, was die Verifikation ergeben hat:

```markdown
**Verifiziert:** TT.MM.JJJJ gegen v1.4.10 — belegt
(`app/services/email_service.py` → `_fehlergrund`).
Offen ist nur die Entscheidung, ob …
```

Die nächste Auswertung verifiziert einen solchen Eintrag **nicht neu**. Sie
prüft nur, ob sich an den im Beleg genannten Pfaden seither etwas bewegt hat
(`git log <ref>..HEAD -- <pfade>`); ist dort nichts passiert, gilt der Beleg
weiter. Ein frischer Eintrag hat kein `Verifiziert`-Feld — er ist unverifiziert,
und genau das soll man sehen.

**„Notieren" ist kein Ausgang.** Es klingt nach Entscheidung, ist aber
Vertagung, und genau daran wächst die Datei. Wo etwas später wieder relevant
wird, ist der richtige Ausgang „Abhaken **mit Trigger**".

---

## Offen

### 2026-10-18 — Wartung im Maintenance-Modus: Kandidat für einen Agenten

**Thema:** CI/CD

**Fundort:** Abhängigkeiten (`pyproject.toml`), Security-Hinweise (pip-audit /
Dependabot), GitHub Actions.

**Beobachtung:** Im Maintenance-Modus fallen fast nur noch Security-Patches und
Paket-Updates an. Ein Agent (Claude Agent SDK in einer monatlichen GitHub Action)
könnte Hinweise lesen, aktualisieren, Tests laufen lassen und bei Grün einen PR
öffnen, bei Rot den Fehler beschreiben. Der Mensch prüft nur noch den PR.

**Ursprung:** Session vom 18.10.2026 im Munica-Repo (Gespräch über Claude-Guthaben
und Agenten).

**Einschätzung:** Vorläufig. Passt gut zum Maintenance-Modus. Kosten laufen über
das API-Guthaben (dasselbe wie der Munica-Bot) → eigener Workspace mit eigenem
Limit. Nie automatisch mergen oder deployen; nur PRs.

### 2026-09-09 — Kein „E-Mail erneut senden" im Admin; Nachsenden geht nur über Statuswechsel

**Thema:** E-Mail-Versand

**Fundort:** `app/routers/admin.py:294` (`sende_status_email` nur im
Statuswechsel-Pfad), `app/routers/bestellungen.py:56` und
`app/routers/webhooks.py:75` (Bestellbestätigung nur im Bestell-/Webhook-Pfad).

**Beobachtung:** Schlägt ein Versand fehl, gibt es keinen Weg, dieselbe Mail
noch einmal auszulösen. Der Stakeholder hat am 09.09. den Status von
Bestellung #37 auf `neu` → `in_bearbeitung` → `abholbereit` zurückgeschaltet,
um die Abholbereit-Mail erneut zu triggern — das ist die einzige verfügbare
Methode und erzeugt zwei irreführende Einträge im Verlauf. Die
Bestellbestätigung lässt sich überhaupt nicht nachsenden.

**Ursprung:** Störungsanalyse Brevo-Ausfall vom 31.08.2026 (Bestellung #37),
Session vom 09.09.2026.

**Einschätzung:** Vorläufig. Ein Knopf „erneut senden" pro Verlaufseintrag wäre
naheliegend, ist aber ein neues Feature — im Maintenance-Modus nicht
selbstverständlich gerechtfertigt. Gegenargument: Bei ~1 Bestellung/Monat ist
der Statuswechsel-Umweg zumutbar, solange die Ursache eines Fehlers jetzt im
Verlauf steht. Frage für die Auswertung: Wie oft kommt das realistisch vor?

### 2026-09-09 — Ein fehlgeschlagener Mailversand löst keine Benachrichtigung aus

**Thema:** E-Mail-Versand

**Fundort:** `app/services/email_service.py` → `_log_email` (Ausgang
`email_fehler`); `docs/runbook-incident.md`; HTTP/TLS-Monitoring aus #111.

**Beobachtung:** Der Versand für Bestellung #37 scheiterte am 31.08.2026. Bemerkt
wurde es am 09.09.2026 — neun Tage später, und nur weil der Stakeholder ohnehin
ins Dashboard schaute. Das bestehende Monitoring prüft Erreichbarkeit und TLS,
nicht den Erfolg der Fachlogik. Ein `email_fehler` bleibt still im admin_log
stehen. Der Kunde von #37 hat weder Bestellbestätigung noch Abholbereit-Mail
erhalten und wartete neun Tage ohne Rückmeldung.

**Ursprung:** Störungsanalyse Brevo-Ausfall vom 31.08.2026, Session vom
09.09.2026.

**Einschätzung:** Vorläufig, aber von den Befunden dieser Session der mit dem
grössten Kundeneffekt — ein Ausfall bleibt beliebig lange unbemerkt. Denkbar
schlank: der bestehende Healthcheck meldet die Zahl der `email_fehler` der
letzten 24 h, oder der Admin zeigt einen Zähler ungelesener Fehler. Ein
zusätzlicher Kanal für die Fehlermeldung selbst (SMS, Push) wäre naheliegend,
scheitert aber daran, dass die Störung genau den Kanal betraf, über den
benachrichtigt würde.

### 2026-09-09 — Fly.io hat keine feste ausgehende IP; IP-Allowlists bei Drittdiensten sind darum untauglich

**Thema:** Betrieb / externe Dienste

**Fundort:** `fly.toml`; `fly ips list` zeigt nur eingehende IPs, keine
Egress-IP allokiert.

**Beobachtung:** Die ausgehende IP der Maschine wechselt: am 31.08.2026 meldete
Brevo `2605:4c40:159:f110::2574` (IPv6), am 09.09.2026 antwortete dieselbe
Maschine mit `167.88.159.93` (IPv4). fly.io routet ausgehenden Verkehr über
einen gemeinsamen NAT-Pool. Eine einzelne IP bei einem Drittdienst
freizuschalten hält deshalb nicht; eine feste Egress-IP ist bei fly.io ein
kostenpflichtiges Extra (`fly ip allocate-egress`).

**Ursprung:** Störungsanalyse Brevo-Ausfall vom 31.08.2026, Session vom
09.09.2026.

**Einschätzung:** Vorläufig. Betrifft aktuell nur Brevo, gilt aber für jeden
Dienst mit IP-Allowlist — auch Stripe, falls dort je eine aktiviert wird.
Kandidat für einen Absatz in `docs/arc42.md` (Randbedingungen) statt für einen
Vorgang. Für Brevo selbst ist die Konsequenz bereits gezogen: IP-Prüfung im
Brevo-Konto deaktiviert, nicht eine IP freigegeben.

### 2026-09-27 — Workflow-Updates lösen einen Produktiv-Deploy mit Versionssprung aus

**Thema:** CI/CD

**Fundort:** `.github/workflows/deploy.yml`, `paths-ignore` (nimmt nur `docs/**`,
`**.md`, `mkdocs.yml` und `docs.yml` aus).

**Beobachtung:** Ein Merge, der nur Workflow-Dateien ändert, baut und deployt die
App neu und erhöht den Patch-Tag. Am 27.09. gab das für einen Monitor-Umbau und
drei Dependabot-Bumps (checkout, setup-uv, Docker-Actions) zwei neue Versionen
(v1.4.13, v1.4.14) und vier Deploy-Läufe, zwei davon durch `cancel-in-progress`
abgebrochen. Am App-Code hatte sich nichts geändert. Dependabot schlägt wöchentlich
Action-Bumps vor, jeder Merge kostet so einen Deploy und rund 5 Actions-Minuten.

**Ursprung:** Umbau der Monitore auf `monitor.yml` (PR #188) und Aufräumen der
Dependabot-PRs #177, #182, #187.

**Einschätzung:** Vorläufig. Ein Deploy-Workflow, der sich selbst ändert, sollte
wohl deployen (sonst wird eine Änderung am Deploy erst beim nächsten App-Commit
wirksam). Denkbar wäre, nur die anderen Workflows (`lint.yml`, `monitor.yml`)
in `paths-ignore` aufzunehmen. Bei der geringen Frequenz eher kosmetisch.

**Erneut beobachtet 2026-10-16:** Die Dependabot-PRs #189 (Docker-Actions) und
#190 (setup-uv) gaben nacheinander zwei Deploys und zwei Versionen (v1.4.15,
v1.4.16), wieder ohne App-Änderung. Diesmal ohne Abbruch, weil #190 erst nach
Ende des ersten Deploys gemergt wurde.

### 2026-10-16 — Python-Version an fünf Stellen gepinnt, keine zentrale Quelle

**Thema:** CI/CD

**Fundort:** `python-version: "3.13"` in `deploy.yml`, `lint.yml`, `monitor.yml`,
`docs.yml`; `FROM python:3.13-slim` im `Dockerfile`. `pyproject.toml` sagt nur
`requires-python = ">=3.13"`, eine `.python-version` gibt es nicht.

**Beobachtung:** `docs.yml` hatte als einziger Workflow keinen Pin. Mit dem
Erscheinen von Python 3.15 wählte uv diese Version; Pillow 12.2.0 (via `fpdf2`)
hat dafür kein Wheel, der Source-Build scheiterte, die Pages-Site blieb auf dem
Stand vom 27.09. Behoben durch Pin in `docs.yml` (938c3c0). Ein Wechsel auf eine
neue Python-Version muss alle fünf Stellen treffen; eine vergessene Stelle fällt
erst auf, wenn die nächste Python-Version erscheint.

**Ursprung:** Fehlgeschlagener Docs-Deploy beim Push von c385a7e.

**Einschätzung:** Vorläufig. Eine `.python-version` im Repo würde uv lokal und in
allen Workflows ohne expliziten Pin steuern; das `Dockerfile` bliebe eine zweite
Stelle. Kein Handlungsdruck, solange alle Stellen gepinnt sind.

**Nachtrag 2026-11-23:** Dieselbe Ursache trifft auch die lokale Entwicklung:
`make test` (`uv run pytest`) wählt ohne `.python-version` Python 3.15, der Build
von `watchfiles` bricht ab. Lokal lief die Suite nur mit
`uv run --python 3.13 --all-extras pytest`. Das spricht für die `.python-version`.

### 2026-10-08 — Geteiltes Actions-Kontingent kann den Monitor von aussen stilllegen

**Thema:** Betrieb / externe Dienste

**Fundort:** GitHub-Konto (Plan Free, 2000 Linux-Minuten/Monat), geteilt mit
den anderen Repos des Kontos; `.github/workflows/monitor.yml`.

**Beobachtung:** Im Oktober waren nach 8 Tagen schon 1172 Minuten verbraucht,
davon 910 durch ein anderes Repo; Olivalle selbst 27. Im September lag das
Konto bei 2605 Minuten. Ist das Kontingent erschöpft, laufen keine Workflows
mehr, auch `monitor.yml` nicht, und Healthchecks.io meldet DOWN, obwohl der
Shop läuft.

**Ursprung:** Billing-API-Auswertung bei der Nachmessung des 4-h-Takts.

**Einschätzung:** Vorläufig. Die Ursache liegt ausserhalb dieses Repos.
Olivalle kann nur die Folge abfedern (Runbook-Hinweis: bei DOWN erst das
Kontingent prüfen) oder den Verbrauch der anderen Repos im Blick behalten.

**Nachtrag 2026-12-01 — Gegenbeleg:** Die Billing-API zeigt für dieses Repo in
keinem Monat einen verrechneten Betrag (`netAmount` 0 im August, September,
Oktober und November), auch nicht im September, als das Kontingent erschöpft war
und ein privates Repo darüber hinaus abgerechnet wurde. Im August hätte Olivalle
mit 847 Minuten zusammen mit dem privaten Repo die 2000 überschritten, verrechnet
wurde trotzdem nichts. Grund: Das Repo ist öffentlich, und GitHub-gehostete
Standard-Runner sind für öffentliche Repos kostenlos und zählen nicht gegen das
Kontingent. Ein erschöpftes Kontingent legt `monitor.yml` damit nicht still.
Dieselbe Annahme („jeder Lauf kostet eine abgerechnete Minute") steht auch im
Nachtrag 2026-09-27 von `docs/adr-backup-strategie.md` und im Kommentar von `.github/workflows/monitor.yml` (Z. 3–5; Änderung dort löst einen
Deploy aus, darum mit der nächsten Code-Änderung bündeln); arc42 §7 ist schon
korrigiert. Der 4-h-Takt bleibt
trotzdem sinnvoll, aber dieses Argument trägt ihn nicht. Vorschlag für die
nächste Auswertung: **Verworfen**, und das ADR richtigstellen.

### 2026-11-23 — Google Fonts werden geladen, die Datenschutzerklärung erwähnt Google nicht

**Thema:** Betrieb / externe Dienste

**Fundort:** `templates/base.html` und `templates/neu/base.html` (Schriften von `fonts.googleapis.com`); `templates/datenschutz.html`.

**Beobachtung:** Beide Fassungen der Kundenseite laden ihre Schriften direkt bei Google. Dabei geht die IP-Adresse der Besucher an Google. Die Datenschutzerklärung nennt Stripe und Brevo, Google aber nicht.

**Ursprung:** Merge-Review des parallelen Frontends unter `/neu`; besteht unabhängig davon schon in der bisherigen Fassung.

**Einschätzung:** Vorläufig. Zwei Wege: Schriften selbst ausliefern (dann entfällt die Verbindung zu Google) oder die Datenschutzerklärung ergänzen. Der erste Weg ist sauberer; rechtliche Einordnung ist Sache des Inhabers.

### 2026-11-23 — Tests lesen die lokale `.env` mit und laufen darum lokal grün, in der CI rot

**Thema:** CI/CD

**Fundort:** `app/config.py` (`env_file: ".env"`); `tests/conftest.py`; Auslöser waren drei Tests in `tests/test_neu_frontend.py`.

**Beobachtung:** Tests, die auf Rechnung bestellen, brauchen `QR_IBAN`. Lokal kommt der Wert aus `.env`, in der CI fehlt er, die Bestellung endet mit 400. Nach dem Merge von PR #194 stoppte deshalb der Deploy im Job `test`; es brauchte PR #195. Die betroffenen Tests ersetzen die QR-Erzeugung jetzt selbst, das Grundproblem bleibt: Jeder neue Test kann sich unbemerkt auf lokale Einstellungen stützen.

**Ursprung:** Release des parallelen Frontends unter `/neu`.

**Einschätzung:** Vorläufig. Ein Fixture in `conftest.py`, das die Einstellungen für Tests auf feste Werte setzt (oder das Lesen der `.env` unter pytest abschaltet), würde lokal und CI angleichen. Bis dahin hilft ein Gegenlauf mit `QR_IBAN=""` vor dem Merge.

### 2026-11-23 — Paralleles Frontend `/neu`: offene Punkte bis zum Entscheid des Inhabers

**Thema:** Frontend `/neu`

**Fundort:** `templates/neu/`, `static/js/neu.js`, `static/images/neu/`, `docs/adr-index.md`.

**Beobachtung:** Vier Dinge sind bewusst offen geblieben. (1) Solange beide Fassungen bestehen, sind die Kundenvorlagen doppelt zu pflegen; die Rabattcode- und Versandlogik der Kasse liegt als Kopie in `templates/neu/checkout.html` und ist gegen Auseinanderlaufen nicht per Test abgesichert (die Rechtstexte und die Kassenfelder sind es). (2) Für das parallele Frontend gibt es keinen ADR; der Entscheid «alt oder neu» gehört als ADR festgehalten. (3) Die Stimmungsbilder sind KI-generiert und stehen neben den Herkunftstexten; «Symbolbild» steht nur in der Fusszeile und im Alt-Text. (4) Der Test «nur Texte der bestehenden Seite» deckt die Startseite ab, nicht Fusszeile und übrige Seiten. Eine echte Bestellung über `/neu` (v. a. Stripe-Rückkehr) steht noch aus — Testplan Story 16.

**Ursprung:** Zwei Durchgänge `merge-reviewer` vor PR #194.

**Einschätzung:** Vorläufig. Alles hängt am Entscheid des Inhabers: Fällt er, wird eine Fassung entfernt und (1) und (4) erledigen sich; (2) und (3) sind dann zu klären. Verwandt: Issue #184 (langsames Einstiegsbild der bestehenden Seite) entfällt, falls die neue Fassung übernimmt.

## Erledigt

Abgeschlossene Einträge kommen hier eingedampft hin —
eine Zeile mit Ausgang und Verweis; die Begründung lebt dort, wo sie hingehört
(Issue-Body, Commit, Memory). Ausnahme sind verworfene Einträge: die behalten
ihren Gegenbeleg. Wächst der Abschnitt, zieht er in eine eigene
`beobachtungen-archiv.md` um.

- **2026-09-27 — Uptime-Monitor alle 10 Minuten macht den Actions-Verbrauch unplanbar** → gemessen und behoben: drei Monitore in `monitor.yml` zusammengelegt, Takt 4 h. Zahlen und Begründung: `docs/adr-backup-strategie.md`, Nachtrag 2026-09-27.
- **2026-10-08 — Gedrosselter 4-h-Takt lässt dem Uptime-Alarm nur knapp eine Stunde Puffer** → Doku: eingetreten (7 Fehlalarme vom 23.11. bis 01.12., Lücken bis 18,2 h), Nutzer-Entscheid Grace 8 → 16 h. Zahlen und Begründung: `docs/adr-backup-strategie.md`, Nachtrag 2026-12-01.
