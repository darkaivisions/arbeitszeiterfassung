# Arbeitszeiterfassung

🇬🇧 [English version](README.md) · 🇩🇪 Deutsch

> **Zwei Repositories:** Dieses private enthält die Einzeldatei-App, Anleitung und Screenshots. Das öffentliche [`arbeitszeiterfassung-web`](https://github.com/darkaivisions/arbeitszeiterfassung-web) stellt nur die [Web-App für iPhone/iPad](https://darkaivisions.github.io/arbeitszeiterfassung-web/) über GitHub Pages bereit. In keinem liegen persönliche Daten.

**Zeiterfassung, Überstunden und Projektstunden – in einer einzigen HTML-Datei.**
Keine Installation, kein Server, kein Konto. Datei herunterladen, doppelklicken, loslegen.

![Dashboard](screenshots/dashboard-dunkel.png)

> Alle Screenshots zeigen erfundene Demo-Daten.

---

## Inhalt

- [Schnellstart](#schnellstart)
- [Funktionen](#funktionen)
- [Screenshots](#screenshots)
- [Cloud-Sync zwischen mehreren PCs](#cloud-sync-zwischen-mehreren-pcs)
- [Datenschutz & Sicherheit](#datenschutz--sicherheit)
- [Browser](#browser)
- [Rechenregeln](#rechenregeln)
- [Tastenkürzel](#tastenkürzel)
- [Häufige Fragen](#häufige-fragen)
- [Lizenz](#lizenz)

---

## Schnellstart

1. **[`Arbeitszeiterfassung.html`](Arbeitszeiterfassung.html) herunterladen** (Button „Download raw file“) und an einem festen Ort speichern, z. B. `Dokumente`.
2. **Doppelklick** – die App öffnet sich im Browser. Empfohlen: **Google Chrome** oder **Microsoft Edge**.
3. Der **Einrichtungsassistent** führt durch Bundesland, Wochenarbeitszeit, Urlaub, Speicherort (Cloud-Ordner), optionales Passwort und Design.

Fertig. Alles läuft offline; Feiertage bis 2100 und Schulferien aller Bundesländer sind eingebaut.

**Update:** Neue Version herunterladen und die alte Datei **am selben Ort** ersetzen – deine Daten bleiben erhalten.

---

## Funktionen

**Erfassen**
- **Stempeluhr**: Kommen → Pause (beliebig oft) → Gehen. Ohne gestempelte Pause gilt die Standardpause; Hinweis, wenn laut Arbeitszeitgesetz noch Pause fehlt.
- **Monatsansicht** wie eine Tabelle: Beginn, Ende, Pause → Ist, Soll, Saldo, Wochen- (KW) und Monatssummen – automatisch.
- Tagesarten: Arbeit, Urlaub, Krank, Krank mit Kind, Feiertag, Überstundenabbau, Frei.
- **Projektstunden**: Wochen-Stundenzettel (Eingabe `2`, `1,5`, `1:30`, `90m`), Kunde und Stundenbudget pro Projekt, Abgleich mit der Arbeitszeit („noch nicht zugeordnet“).

**Auswerten**
- **Dashboard**: Gesamtsaldo, Saldo Jahr/Monat/Woche, Resturlaub, Krankheitstage, Plus-/Minusstunden pro Woche oder Monat.
- **Projekte im Verhältnis zur Arbeitszeit**: gestapeltes Diagramm, Anteile, Budget-Fortschritt.
- **Jahreskalender** mit Feiertagen, Schulferien, Urlaub und Krankheit.
- **Export** als Excel (ein Blatt pro Monat, Projektmonat) und als Sicherungsdatei.
- **Import** bestehender Tabellen (`.ods`, `.xlsx`).

**Bedienung**
- **Minimal-Ansicht**: nur das Wesentliche – große Uhr, runde Stempel-Knöpfe, voraussichtlicher Feierabend, Woche und Saldo.
- **10 Designs** + „Automatisch“ (Hell/Dunkel des Systems), dezente Animationen (abschaltbar).
- Einklappbare Seitenleiste, funktioniert auch am Handy-Bildschirm.
- **Deutsch oder Englisch**: automatisch nach Browsersprache oder unter *Einstellungen → Design → Sprache*.
- **Bundesland wählbar**: gesetzliche Feiertage aller 16 Länder (2000–2100) und Schulferien (aktualisierbar, manuell ergänzbar).

**Sicherheit der Daten**
- Jede Eingabe wird **sofort gespeichert** – es gibt keinen Speichern-Knopf.
- **Automatische Sicherungen** mit Versionsverlauf; vor jedem Laden, Import oder Löschen wird der aktuelle Stand gesichert.
- **Cloud-Sync** über den Ordner von OneDrive, Dropbox, Google Drive, Nextcloud …
- **Verschlüsselung** (AES-256) für alles, was die App verlässt.

---

## Screenshots

| | |
|---|---|
| ![Dashboard hell](screenshots/dashboard-hell.png) **Dashboard** (Design „Hell“) | ![Monatsansicht](screenshots/monat.png) **Monatsansicht** (Design „Papier“) |
| ![Projekte](screenshots/projekte.png) **Projekt-Auswertung** (Design „Ozean“) | ![Jahreskalender](screenshots/jahreskalender.png) **Jahreskalender** (Design „Wald“) |
| ![Minimal](screenshots/minimal.png) **Minimal-Ansicht** | ![Minimal Neon](screenshots/minimal-neon.png) **Minimal-Ansicht** (Design „Neon“) |
| ![Einrichtung](screenshots/einrichtung.png) **Einrichtungsassistent** | ![Cloud-Sync](screenshots/cloud-sync.png) **Cloud-Sync** |

**Alle 10 Designs**

![Designs](screenshots/themes.png)

**Am Handy** (volle Ansicht und Minimal-Ansicht)

<img src="screenshots/handy.png" alt="Handy-Ansicht" width="520">

---

## Cloud-Sync zwischen mehreren PCs

Die App verbindet sich **nicht selbst** mit dem Internet. Stattdessen nutzt sie den Ordner, den dein Cloud-Programm ohnehin synchronisiert:

1. Im Cloud-Ordner (OneDrive, Dropbox, Google Drive, Nextcloud, MagentaCLOUD …) einen Unterordner anlegen, z. B. `Arbeitszeit`.
2. In der App: *Einstellungen → Cloud-Sync → „Cloud-Ordner wählen …“* (oder im Einrichtungsassistenten) und diesen Ordner wählen.
3. Auf jedem weiteren PC denselben Ordner wählen – die Daten werden zusammengeführt.

Die App legt dort `arbeitszeit-sync.json` und den Unterordner `Sicherungen/` ab. Der Abgleich läuft automatisch (eigene Änderungen nach wenigen Sekunden, fremde alle 30 Sekunden).
Änderungen werden **pro Tag zusammengeführt**, nicht überschrieben. Vor jeder Übernahme wird gesichert, und wenn ein Abgleich viele Einträge löschen würde, fragt die App vorher nach.

Kein Cloud-Dienst? Dann einen Ordner auf einem USB-Stick oder einer zweiten Festplatte wählen.

---

## Datenschutz & Sicherheit

- **Deine Daten bleiben bei dir**: Sie liegen im Browser deines PCs und – wenn gewählt – in deinem eigenen Cloud-Ordner. Es gibt keinen Server, kein Tracking, keine Werbung.
- Die App geht nur ins Internet, wenn du in den Einstellungen ausdrücklich **„Kalenderdaten aktualisieren“** klickst (Schulferien von der [OpenHolidays API](https://www.openholidaysapi.org/)).
- **Verschlüsselung (optional, empfohlen):** Mit einem Passwort werden Cloud-Datei, Sicherungsdateien und Exporte verschlüsselt (AES-256-GCM, PBKDF2-SHA-256 mit 600 000 Runden, nur die Web-Crypto-API des Browsers). Verschlüsselte Dateien enden auf `.enc`.

> ⚠ **Das Passwort kann niemand wiederherstellen.** Wer es vergisst, kann verschlüsselte Exporte, Sicherungen und die Cloud-Datei nicht mehr öffnen. Die App lässt das Passwort erst setzen, wenn du das bestätigt hast.

---

## Browser

| Gerät / Browser | App | Abgleich mit anderen Geräten |
|---|---|---|
| **Chrome, Edge** (Windows, Linux, Mac) | ✅ per Doppelklick | ✅ automatisch über den Cloud-Ordner |
| **Safari am Mac** | ✅ | ✅ „Abgleich per Datei“ (ein Klick, siehe unten) |
| Firefox, Brave | ✅ | ✅ „Abgleich per Datei“ |
| **iPhone / iPad** | ✅ über die [Web-App](https://darkaivisions.github.io/arbeitszeiterfassung-web/) → *Teilen → Zum Home-Bildschirm* | ✅ „Abgleich per Datei“ |

### Apple-Geräte

- **Mac:** Mit Chrome oder Edge funktioniert alles automatisch, auch mit **iCloud Drive**. Den Sync-Ordner im Finder per Rechtsklick auf **„Immer auf diesem Mac behalten“** stellen, sonst lagert macOS die Datei aus. Ein Doppelklick öffnet meist Safari: besser *Rechtsklick → Öffnen mit → Chrome*.
- **Safari am Mac:** Safari erlaubt keinen dauerhaften Ordnerzugriff. Abgeglichen wird deshalb per Datei: *Einstellungen → Cloud-Sync → „Cloud-Datei abgleichen …“*, `arbeitszeit-sync.json` aus dem Cloud-Ordner wählen und die heruntergeladene Datei zurücklegen (alte ersetzen). Tipp: Safari → Einstellungen → Allgemein → „Speicherort für Downloads: Bei jedem Download fragen“. Erlaubt Safari einer per Doppelklick geöffneten Datei keinen Speicher, erklärt die App beim Start, was zu tun ist.
- **iPhone / iPad:** Aus der Dateien-App geöffnet, zeigt iOS die Datei nur als Vorschau, ohne Speicher. Deshalb gibt es die [Web-App](https://darkaivisions.github.io/arbeitszeiterfassung-web/): in Safari öffnen → *Teilen → Zum Home-Bildschirm*. Sie läuft dann offline, und die Daten bleiben auf dem Gerät. Abgleich per Datei über *Teilen → In Dateien sichern*.
- Tastenkürzel am Mac: **⌥M** (Minimal-Ansicht), **⌘B** (Seitenleiste).

Wer gar keinen Abgleich nutzt, hat die Daten **nur im Browser**. Browserdaten löschen oder ein neuer PC bedeutet dann Datenverlust – bitte regelmäßig über *Einstellungen → Kopie herunterladen* sichern.

---

## Rechenregeln

| Tagesart | Soll | Ist |
|---|---|---|
| Arbeit | Wochentags-Soll (z. B. Mo–Do 8:00, Fr 7:00), an Feiertagen 0 | (Ende − Beginn) − Pause |
| Urlaub, Krank, Krank mit Kind, Feiertag | Wochentags-Soll | = Soll (Saldo 0) |
| Überstundenabbau | Wochentags-Soll | 0 (Saldo = −Soll) |
| Frei (ohne Soll) | 0 | erfasste Zeit |

- Vergangene Arbeitstage ohne Eintrag werden als „offen“ markiert und zählen nicht.
- Der laufende Tag zählt erst nach „Gehen“ in den Saldo.
- Arbeit an einem Feiertag ist komplett Plus.
- Hinweise nach Arbeitszeitgesetz: Pause unter 30 min bei mehr als 6 h, unter 45 min bei mehr als 9 h, Arbeitszeit über 10 h.

---

## Tastenkürzel

| Kürzel | Funktion |
|---|---|
| `Alt` + `M` (Mac: `⌥` + `M`) | Minimal-Ansicht ein/aus |
| `Strg` + `B` (Mac: `⌘` + `B`) | Seitenleiste ein-/ausklappen |
| `Enter` | im Einrichtungsassistenten: weiter |
| `Enter` / Pfeiltasten / `Tab` | im Projekt-Stundenzettel: zum nächsten Feld |

---

## Häufige Fragen

**Wo sind meine Daten gespeichert?**
Im Browser (IndexedDB) auf deinem PC – und zusätzlich in deinem Cloud-Ordner, wenn du einen gewählt hast.

**Ich habe einen neuen PC. Wie bekomme ich meine Daten?**
Mit Cloud-Sync: Datei öffnen, im Assistenten denselben Cloud-Ordner wählen. Ohne: auf dem alten PC *Kopie herunterladen*, auf dem neuen *Sicherungsdatei laden …*.

**Ich habe mich vertippt / etwas gelöscht.**
*Einstellungen → Speichern & Sicherungen*: jeden früheren Stand per Klick wiederherstellen.

**Kann ich meine alte Excel-/LibreOffice-Tabelle übernehmen?**
Ja – im Assistenten „Excel-/LibreOffice-Datei übernehmen“ oder unter *Einstellungen → Import aus Excel / LibreOffice*. Vorher wird automatisch gesichert.

**Ersetzt die App eine offizielle Zeiterfassung meines Arbeitgebers?**
Nein. Sie ist ein persönliches Werkzeug; maßgeblich sind die Vorgaben deines Arbeitgebers.

---

## Lizenz

[MIT](LICENSE) – frei nutzbar, veränderbar und weitergebbar, ohne Gewähr.
