# Coffee Coach – Checkliste für die Google-Play-Veröffentlichung

Stand der Prüfung: 23. August 2026. Google ändert Anforderungen jährlich –
bei deutlicher Verzögerung der Veröffentlichung vorher in der Play Console
gegenprüfen.

## 0. Zeitkritisch: Ziel-API-Level

Google Play verlangt ab **31. August 2026** für alle neuen Einreichungen
mindestens **targetSdk 36 (Android 16)**. Das Projekt wurde bereits darauf
angehoben (siehe `app/build.gradle`). Du musst dafür in Android Studio unter
**Tools → SDK Manager → SDK Platforms** die Kachel **"Android 16.0
(Baklava)"** anhaken und installieren, falls noch nicht vorhanden, sonst
schlägt der nächste Gradle-Sync fehl.

## 1. Was ich bereits umgesetzt habe (Code-Sicherheit)

| Thema | Vorher | Jetzt |
|---|---|---|
| Backup-Zugriff auf die DB | `allowBackup="true"` – DB per `adb backup` ohne Root auslesbar | `allowBackup="false"` |
| Zugriff durch andere Apps auf 127.0.0.1 | ungeschützt | Zufalls-Token pro App-Start, als Cookie geprüft, sonst HTTP 403 |
| Bekannte CVE | `python-multipart==0.0.9` (CVE-2024-53981, DoS) | auf `0.0.20` (gepatcht) angehoben |
| WebView-Navigation | konnte theoretisch jeden Host laden | auf `127.0.0.1`/`localhost` beschränkt |
| WebView-Dateizugriff | Standard (aktiv) | `allowFileAccess`/`allowContentAccess` deaktiviert |
| HTTP-Security-Header | keine | CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy |
| Übergroße Requests | ungeschützt | 5-MB-Limit serverseitig |
| Host-Header-Spoofing | ungeschützt | `TrustedHostMiddleware` auf 127.0.0.1/localhost |
| Fehlerbehandlung bei ungültiger ID | 500-Fehler mit Stacktrace-Risiko | sauberes 404 |
| Server-Versions-Banner | `Server: uvicorn/x.y` sichtbar | deaktiviert |
| Ziel-API-Level | 34 (blockiert Veröffentlichung ab 31.8.26) | 36 |
| Edge-to-Edge (durch API 36 erzwungen) | nicht behandelt | Insets-Padding ergänzt |

**Bewusst nicht geändert / Kompromiss:** Die Content-Security-Policy erlaubt
`'unsafe-inline'` für Skripte, weil die Templates aktuell mit Inline-
`onclick`-Handlern arbeiten (v. a. `shot_form.html`, `bean_form.html`). Eine
vollständige Migration auf externe JS-Dateien mit strikter CSP wäre die
nächste sinnvolle Ausbaustufe, ist aber ein größerer Refactor der
Templates – sag Bescheid, falls du das als nächsten Schritt willst.

**Nicht aktiviert, weil riskant ohne Testmöglichkeit meinerseits:**
Code-Verkleinerung (`minifyEnabled true` / R8) für den Release-Build. Das
würde die APK/AAB verkleinern und Reverse-Engineering leicht erschweren,
ist mit Chaquopys nativer Python-Einbettung aber ein bekannter Quell für
schwer greifbare Laufzeitfehler. Falls gewünscht, aktiviere ich es – dann
bitte den Release-Build danach vollständig durchklicken (alle Seiten,
Formulare, Bilder) bevor du veröffentlichst.

### Ergänzung: Backup-Funktion

Speichern und Laden der Sicherung nutzen den System-Dateidialog (Storage Access Framework). Es kommen **keine neuen Berechtigungen** hinzu, die Angaben im Data-Safety-Formular und in der Datenschutzerklärung bleiben unverändert: Die Daten verlassen das Gerät nur, wenn der Nutzer selbst eine Datei an einem Ort seiner Wahl speichert. Das sollte in der Datenschutzerklärung (Abschnitt 8) als Hinweis ergänzt werden.

## 2. Signierung & Build-Format

- [ ] **Signiertes App Bundle (.aab) erzeugen**, nicht die bisherige APK:
      Android Studio → **Build → Generate Signed App Bundle / APK** →
      **Android App Bundle** wählen (Play verlangt seit Langem AAB statt APK
      für neue Apps).
- [ ] Beim ersten Mal **neuen Keystore erstellen** (Create new...). Passwort
      und `.jks`-Datei **sicher** aufbewahren (Passwortmanager, verschlüsseltes
      Backup) – **niemals ins Git-Repo committen**.
- [ ] Bei der Ersteinreichung **Play App Signing** aktivieren (Standard-Flow
      der Play Console) – Google verwaltet dann den eigentlichen
      Signaturschlüssel, dein Keystore ist nur noch der "Upload-Key". Verlierst
      du den Upload-Key, kannst du bei Play App Signing über einen
      Support-Prozess einen neuen beantragen (ohne Play App Signing: App
      dauerhaft nicht mehr aktualisierbar).

## 3. Play-Console-Formulare (App-Inhalte)

- [ ] **Datenschutzerklärung-URL** hinterlegen. Entwurf liegt bei:
      `PRIVACY_POLICY_DRAFT.md` – Platzhalter ausfüllen, irgendwo öffentlich
      hosten (GitHub Pages/Google Sites/Notion reichen), URL eintragen.
- [ ] **Data-Safety-Formular** ("Datensicherheit"): da die App **keinerlei
      Daten sammelt oder überträgt**, kannst du durchgehend "Nein" bei "Werden
      Daten erfasst oder weitergegeben?" angeben → Play zeigt dann automatisch
      das Badge "Keine Daten mit Dritten geteilt / Keine Daten erfasst". Das
      ist der stärkste und einfachste Fall für dieses Formular.
- [ ] **Content-Rating-Fragebogen** (IARC) ausfüllen – bei dieser App
      (Kaffee-Tracking, keine Gewalt/Glücksspiel/Nutzerinhalte-Austausch)
      i. d. R. unproblematisch "Everyone"/"USK 0".
- [ ] **Zielgruppe & Inhalt**: Zielgruppe realistisch als Erwachsene/Allgemein
      einstufen, **nicht** "vorwiegend an Kinder gerichtet" ankreuzen (löst
      sonst zusätzliche Google-Families-Auflagen aus, die hier nicht passen).
- [ ] **Werbung**: "Nein, App enthält keine Werbung" (stimmt, kein Ad-SDK
      verbaut).
- [ ] **In-App-Käufe**: "Nein" (nicht vorhanden).
- [ ] **Regierungs-App / Finanz-App / Corona-Tracing** etc.: jeweils "Nein".
- [ ] **Berechtigungen erklären** (falls Google nachfragt, z. B. bei
      manueller Prüfung): Die einzige Berechtigung ist `INTERNET`, benötigt
      ausschließlich für die App-interne Kommunikation zwischen WebView und
      dem eingebetteten lokalen Server auf 127.0.0.1 – nicht für echten
      Internetzugriff. Steht so auch in der Datenschutzerklärung.
- [ ] **Exportkontrolle/Verschlüsselung**-Frage: Die App nutzt ausschließlich
      Standard-Bibliotheken (Python `ssl`, Android-Systembibliotheken), keine
      selbstentwickelte Kryptografie. In der Play Console i. d. R. mit "Ja,
      aber nur Standardverschlüsselung / davon ausgenommen" zu beantworten
      (Selbstauskunft, siehe Play-Console-Hilfetext dazu für den exakten
      aktuellen Wortlaut).

## 4. Store-Eintrag (Store Listing)

- [ ] App-Icon 512×512 px (High-Res-Version deines bereits erstellten
      Icons – aktuell liegt es nur in den mipmap-Größen bis 192×192 vor,
      für den Play-Store-Eintrag selbst brauchst du zusätzlich eine 512×512-
      PNG-Version; sag Bescheid, dann rendere ich sie dir nach).
- [ ] Feature-Grafik 1024×500 px.
- [ ] Mindestens 2 Screenshots (empfohlen: vom Tablet, da deine Ziel-Hardware
      ein Tablet ist – Play verlangt ggf. zusätzlich Phone-Screenshots, wenn
      du die App nicht explizit auf Tablets beschränkst).
- [ ] Kurzbeschreibung (max. 80 Zeichen) und ausführliche Beschreibung
      (max. 4000 Zeichen).
- [ ] Kategorie wählen (z. B. "Lifestyle" oder "Food & Drink").
- [ ] Kontakt-E-Mail für den Store-Eintrag.

## 5. Technische Play-Anforderungen (bereits erfüllt)

- ✅ 64-Bit-Support: `arm64-v8a` + `x86_64` – erfüllt Googles 64-Bit-Pflicht.
- ✅ targetSdk 36 nach dem Fix oben.
- ✅ Kein Klartext-Traffic außer zu 127.0.0.1 (Network Security Config).

## 6. Vor dem Upload einmal komplett durchtesten

- [ ] Release-Build (nicht Debug-Build!) auf einem echten Gerät installieren
      und alle Kernfunktionen durchklicken (Bohne anlegen/bearbeiten/
      archivieren/löschen, Shot anlegen/bearbeiten/löschen, Statistiken).
- [ ] Prüfen, dass nach Löschen und Neuinstallation der App die Datenbank
      leer, aber funktionsfähig startet (init_db/Migrations laufen sauber).
- [ ] Prüfen, dass die App nach einem Android-Update/Neustart des Tablets
      weiterhin normal startet.

## 7. Rechtliches (kein Ersatz für echte Rechtsberatung)

Du sitzt in der Schweiz. Falls die App öffentlich (auch kostenlos) über
den Play Store vertrieben wird, lohnt sich eine kurze Prüfung, ob für
deine konkrete Situation (Privatperson vs. gewerblich, Zielmarkt
Schweiz/EU) eine Impressumspflicht oder weitergehende DSGVO-Pflichten
gelten – das hängt u. a. davon ab, ob die Veröffentlichung als rein
privates Hobbyprojekt oder als geschäftliche Tätigkeit einzustufen ist.
Ich bin kein Anwalt und dies ist keine Rechtsberatung; im Zweifel kurz
mit einer Fachperson oder einer Plattform wie eRecht24 abklären.
