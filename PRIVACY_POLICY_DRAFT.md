# Datenschutzerklärung – Coffee Coach

*Stand: [DATUM EINTRAGEN]*

Diese Datenschutzerklärung gilt für die Android-App **Coffee Coach** ("die App").

## 1. Verantwortlicher

[DEIN NAME / GGF. FIRMENNAME]
[ADRESSE – bei Veröffentlichung über eine Privatperson genügt i. d. R. eine Kontakt-E-Mail; prüfe die Impressumspflicht für deine Situation, siehe Hinweis am Ende]
E-Mail: [DEINE KONTAKT-E-MAIL]

## 2. Kurzfassung

**Coffee Coach verarbeitet keine Daten außerhalb deines Geräts.** Es gibt keine Registrierung, kein Konto, keine Werbung, keine Analyse-/Tracking-Software und keine Internetverbindung zu externen Servern. Alle eingegebenen Daten (Kaffeebohnen, Espresso-Shots, Notizen, Bewertungen) verbleiben ausschließlich lokal auf deinem Gerät.

## 3. Welche Daten werden verarbeitet?

Die App speichert die Daten, die du selbst einträgst (z. B. Bohnensorte, Röstdatum, Dosierung, Extraktionszeit, Geschmacksnotizen, Bewertungen) in einer lokalen SQLite-Datenbank im privaten, app-internen Speicherbereich deines Geräts. Diese Daten:

- werden **nicht** an uns, an Google oder an Dritte übertragen,
- verlassen **nicht** dein Gerät,
- werden **nicht** für Werbezwecke, Tracking oder Profilbildung verwendet.

## 4. Technische Funktionsweise (zur Transparenz)

Die App startet beim Öffnen einen lokal eingebetteten Webserver, der ausschließlich auf der Loopback-Adresse (127.0.0.1) deines eigenen Geräts erreichbar ist, und zeigt die Benutzeroberfläche darüber an. Die App benötigt die Android-Berechtigung „Internet" ausschließlich für diese geräteinterne Kommunikation zwischen der App-Oberfläche und dem eingebetteten lokalen Server – nicht für eine Verbindung ins Internet.

## 5. Berechtigungen

Die App fordert folgende Berechtigung an:

- **Internet (`android.permission.INTERNET`)**: wird ausschließlich für die interne Kommunikation auf dem Gerät selbst benötigt (siehe Punkt 4), nicht für den Zugriff auf externe Server.

Es werden keine weiteren Berechtigungen (Standort, Kamera, Kontakte, Mikrofon etc.) angefragt.

## 6. Weitergabe an Dritte

Es findet keine Weitergabe von Daten an Dritte statt, da keine Daten das Gerät verlassen.

## 7. Datensicherheit

Die App-Datenbank liegt im privaten, durch das Android-Betriebssystem geschützten App-Speicher und ist für andere Apps nicht zugänglich. Die App verwendet zusätzlich ein pro Sitzung zufällig generiertes Sicherheits-Token, um den internen lokalen Serverzugriff zusätzlich gegen den Zugriff durch andere auf dem Gerät installierte Apps abzusichern. Ein Cloud-Backup der App-Daten ist deaktiviert (`allowBackup=false`).

## 8. Löschung deiner Daten

Du kannst alle Daten jederzeit selbst löschen: über die Android-Systemeinstellungen unter App-Info → Coffee Coach → Speicher → "Daten löschen", oder durch Deinstallation der App.

## 9. Änderungen dieser Erklärung

Wir behalten uns vor, diese Datenschutzerklärung bei Bedarf anzupassen (z. B. bei neuen App-Funktionen). Die jeweils aktuelle Version ist unter [URL DIESER SEITE] abrufbar.

## 10. Kontakt

Bei Fragen zum Datenschutz: [DEINE KONTAKT-E-MAIL]

---

**Wichtiger Hinweis (keine Rechtsberatung):** Dieser Text ist ein Ausgangsentwurf auf Basis der tatsächlichen technischen Funktionsweise der App zum Zeitpunkt der Erstellung. Er ersetzt keine rechtliche Prüfung. Falls du die App kommerziell, unter einem Firmennamen oder mit Zielgruppe außerhalb der Schweiz (z. B. EU/DSGVO) veröffentlichst, lass diesen Text und die Frage einer Impressumspflicht von einer fachkundigen Stelle (z. B. Anwalt/Anwältin oder eine Plattform wie eRecht24/Datenschutz-Generator) prüfen, bevor du sie veröffentlichst. Google Play verlangt für JEDE App eine öffentlich erreichbare Privacy-Policy-URL – host diesen Text z. B. kostenlos über GitHub Pages, Google Sites oder Notion, und trage die URL in der Play Console unter "App-Inhalte → Datenschutzerklärung" ein.
