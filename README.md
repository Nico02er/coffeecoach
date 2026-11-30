# Coffee Coach – Android-Version

Dein bestehender FastAPI/SQLModel-Code (aus `coffee-coach/app/`) läuft hier
**unverändert** als eingebetteter Python-Server, der beim App-Start intern
auf `127.0.0.1:8000` hochfährt. Eine WebView zeigt die bekannte Touch-UI an.
Kein Internetzugriff, keine Cloud – alles läuft lokal auf dem Gerät, die
SQLite-Datenbank liegt im privaten App-Speicher
(`/data/data/com.coffeecoach.app/files/coffee_coach_data/coffee.db`).

Technik: [Chaquopy](https://chaquo.com/chaquopy/) bettet einen echten Python-
Interpreter + deine Pip-Pakete in die APK ein.

## Was übernommen wurde

- `app/database.py`, `app/main.py`, `app/models.py`, `app/routers/*`,
  `app/templates/*`, `app/static/*` – **1:1 aus deinem Originalcode**, nur
  drei kleine Pfad-Anpassungen (relative Pfade → `Path(__file__)`-basiert,
  siehe Kommentare im Code), da unter Android kein festes Arbeitsverzeichnis
  existiert wie auf dem Pi.
- `app/database.py` schreibt die DB jetzt in den Ordner, den
  `MainActivity.kt` über die Umgebungsvariable `COFFEE_COACH_DATA_DIR`
  vorgibt (fällt ohne diese Variable auf das alte Verhalten zurück – der Code
  läuft also weiterhin auch unverändert auf dem Pi).
- `server_main.py` ist neu: startet `uvicorn` in einem Hintergrund-Thread.
- `MainActivity.kt` ist neu: startet Python, wartet bis der Server antwortet,
  lädt dann die WebView.

## Build-Anleitung (Android Studio)

1. **Android Studio** installieren (aktuelle Version, mind. "Koala" oder
   neuer), falls noch nicht vorhanden.
2. Diesen Ordner (`CoffeeCoachAndroid/`) als Projekt öffnen:
   `File → Open` → Ordner auswählen.
3. Falls Android Studio nach einem Gradle-Wrapper fragt bzw. "Gradle wrapper
   not found" meldet: `File → New → Import Project` erneut auf denselben
   Ordner anwenden, oder einmalig lokal `gradle wrapper` ausführen (setzt ein
   installiertes Gradle voraus). Android Studio bietet meist automatisch an,
   den Wrapper zu erzeugen.
4. **Gradle Sync** laufen lassen (Elefanten-Icon oder automatisch beim
   Öffnen). Beim ersten Sync lädt Chaquopy den Python-Interpreter und die
   Pip-Pakete herunter – das kann ein paar Minuten dauern.
5. Falls der Sync bei den Pip-Paketen fehlschlägt (Fehlermeldung rund um
   `pydantic`/`pydantic-core`/"no matching distribution"): in
   `app/build.gradle` von **Variante A** auf **Variante B** umschalten (siehe
   Kommentare dort – reines Pydantic v1, garantiert kompatibel, keine
   Codeänderung nötig).
6. Gerät per USB anschließen (USB-Debugging aktiviert) oder Emulator
   starten, dann auf **Run ▶** klicken.
7. Für eine installierbare APK ohne Studio-Verbindung: `Build → Generate
   Signed App Bundle / APK`, Signing-Key anlegen, `release`-Build wählen.
   Die fertige `.apk` liegt danach unter
   `app/release/app-release.apk` bzw. `app/build/outputs/apk/release/`.

## Bekannte Stolpersteine

- **Pydantic/Rust-Wheel:** FastAPI 0.115 nutzt Pydantic v2, dessen Kern
  (`pydantic-core`) in Rust geschrieben ist. Chaquopy pflegt einen eigenen
  Wheel-Katalog (chaquo.com/pypi) für genau solche Pakete – meistens
  funktioniert es direkt, aber falls nicht: siehe Variante B oben. Dein
  Code nutzt in den Routern nur einfache `Form(...)`-Felder, keine eigenen
  `BaseModel`-Klassen – daher ist der Wechsel auf Pydantic v1 folgenlos.
- **App-Icon:** aktuell ein Platzhalter-System-Icon. In Android Studio per
  Rechtsklick auf `res` → `New → Image Asset` ein eigenes Icon erzeugen.
- **Bildschirmtastatur:** Für die Namensfelder beim Anlegen einer Bohne
  öffnet Android automatisch die System-Tastatur in der WebView – kein
  `squeekboard` o.ä. nötig, das war nur für den Pi-Kiosk-Modus relevant.
- **Kein Autostart nötig:** Anders als beim Pi (systemd-Service) startet der
  eingebettete Server einfach bei jedem App-Start automatisch mit.
- **Datensicherung:** Für ein manuelles Backup/Restore der `coffee.db`
  bräuchtest du zusätzlich einen Export/Import-Weg (z.B. Teilen-Dialog) –
  aktuell nicht enthalten, da im Original auch nicht vorhanden. Sag Bescheid,
  falls du das ergänzt haben willst.

## Projektstruktur

```
CoffeeCoachAndroid/
├── build.gradle, settings.gradle, gradle.properties
├── app/
│   ├── build.gradle              # Chaquopy + Android-Konfiguration
│   ├── src/main/
│   │   ├── AndroidManifest.xml
│   │   ├── kotlin/.../MainActivity.kt
│   │   ├── python/
│   │   │   ├── server_main.py    # neu: startet uvicorn im Hintergrund
│   │   │   └── app/              # dein Originalcode (fast unverändert)
│   │   └── res/                  # Layout, Theme, Network-Security-Config
```


## Neu in dieser Version

- **Wie immer (1 Tap):** Auf der Startseite und der Bohnen-Seite speichert ein Tap das bestbewertete Rezept der Bohne sofort als neuen Shot. Danach lässt sich die Bewertung ändern oder der Shot rückgängig machen.
- **Bohnenvorrat:** Aus Packungsgröße und gezogenen Dosen wird der Restvorrat geschätzt (Balken, ungefähre Anzahl Shots, Warnung bei knapp/leer).
- **Daten und Backup:** Sicherung als JSON (wiederherstellbar) oder CSV (Excel). Speichern und Laden laufen über den System-Dateidialog, die App braucht dafür keine Speicher-Berechtigung. Der Import prüft die Datei vollständig und ersetzt die Daten erst, wenn alles gültig ist.
- **Eingabeprüfung:** Unsinnige Werte (negative Dosis, Zeit 0, zu lange Texte) werden mit verständlicher Meldung abgelehnt. Unerwartete Fehler zeigen eine freundliche Seite statt eines Rohtexts.
- **Lokale Zeit:** Zeiten werden weiterhin in UTC gespeichert, aber in der Zeitzone des Tablets angezeigt (Streak, "Heute/Gestern", Wochentage).
- **Neues Design:** Seitenleiste im Querformat, Rezept-Bon, eigene Bestätigungsdialoge, Schriften lokal eingebunden.

## Offene Punkte, die nur auf dem Tablet prüfbar sind

Der Kotlin-Teil (Dateidialog für Backup und Import, Zeitzone) konnte hier nicht kompiliert und nicht auf einem Gerät getestet werden. Nach dem ersten Build bitte einmal prüfen: Sicherung speichern, App-Daten löschen, Sicherung wiederherstellen.
