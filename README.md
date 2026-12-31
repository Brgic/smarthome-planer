<p align="center">
  <img src="icon.svg" width="96" alt="SmartHome Planer Icon">
</p>

<h1 align="center">SmartHome Planer</h1>

<p align="center">
  Installationsliste für Smart-Home-Projekte – Komponenten, IP-Adressen und Server an einem Ort.<br>
  Läuft offline auf dem Handy, Export als PDF.
</p>

<p align="center">
  <a href="https://brgic.github.io/smarthome-planer/"><b>➜ App öffnen</b></a>
</p>

---

## Funktionen

- **Komponenten pro Raum** – was smart werden soll, welches Gerät, Verbindung und Status
- **Verbindungsarten** – WLAN, LAN, Zigbee, Z-Wave, Thread/Matter, Bluetooth, KNX, Funk 433/868 MHz
- **IP, MAC und Hostname** – nur bei WLAN- und LAN-Geräten, mit Warnung bei doppelter IP
- **Mehrere Server** – Name, Hardware, IP, Port und Beschreibung; Geräte lassen sich einem Server zuordnen
- **Status** – geplant → bestellt → installiert → fertig
- **Suche und Filter** – nach Raum, Verbindung, Server und IP; Status und Gerät mit Mehrfachauswahl
- **Mehrere Projekte** – z. B. eines pro Kunde, mit Kunde, Adresse und Datum
- **PDF-Export** – Server und Komponenten nach Raum gruppiert; ein aktiver Filter wird übernommen und vermerkt
- **Dunkelmodus** – automatisch nach Systemeinstellung oder fest Hell/Dunkel
- **Offline** – nach dem ersten Öffnen ohne Internet nutzbar
- **Backup** – Export und Import als JSON

## Installation (Android)

1. **https://brgic.github.io/smarthome-planer/** in Chrome öffnen
2. Menü **⋮** → **App installieren** bzw. **Zum Startbildschirm hinzufügen**
3. Die App startet danach wie eine normale App, ohne Browserleiste

Auf dem iPhone geht das gleich über Safari → Teilen → **Zum Home-Bildschirm**.

## PDF erstellen

In der App auf **📄 PDF** tippen und im Druckdialog **Als PDF speichern** wählen.

## Datenschutz

Alle Daten bleiben **nur auf deinem Gerät** im lokalen Speicher des Browsers.
Es gibt keinen Server, kein Konto und kein Tracking.

> **Tipp:** Wenn du die Browserdaten löschst oder die App deinstallierst, sind die Daten weg.
> Mach deshalb regelmässig ein Backup über **⋯ → Backup speichern (JSON)**.

## Technik

- Eine einzelne `index.html` mit HTML, CSS und JavaScript, ohne Frameworks und Abhängigkeiten
- PWA mit `manifest.json` und Service Worker (`sw.js`) für den Offline-Betrieb
- Hosting über GitHub Pages

| Datei | Zweck |
|---|---|
| `index.html` | die komplette App |
| `manifest.json` | App-Name, Farben und Icons für die Installation |
| `sw.js` | Offline-Cache |
| `icon.svg`, `icon-192.png`, `icon-512.png` | App-Icons |

Bei einer neuen Version die Cache-Nummer in `sw.js` erhöhen (`smarthome-planer-vX`), damit installierte Apps das Update laden.

## Lizenz

Der Code steht unter der [MIT-Lizenz](LICENSE).
