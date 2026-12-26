# FilaDock – Firmware

**Deutsch** · [English](#english)

![FilaDock mit Spule](filadock.jpg)

Der FilaDock ist eine Spulenwaage mit Touch-Display. Spule draufstellen, und er liest den [OpenPrintTag](https://openprinttag.org) in der Nabe, wiegt den Rest und schreibt ihn zurück auf den Tag.

Hier liegt nur die fertige Firmware. Druckteile, Teileliste, Verkabelung und Zusammenbau stehen auf den Modellseiten bei [Printables](https://www.printables.com/model/1961554) und [MakerWorld](https://makerworld.com/models/3920398).

## Herunterladen

Unter [**Releases**](../../releases/latest):

| Datei | Wofür | Flash-Adresse |
|---|---|---|
| `filadock_…_komplett_0x0.bin` | Erstinstallation | `0x0` |
| `filadock_…_update_0x10000.bin` | Update, behält Kalibrierung, WLAN und Kopplung | `0x10000` |

## Aufspielen

Du brauchst Chrome oder Edge und ein USB-C-Kabel, das auch Daten überträgt.

1. <https://espressif.github.io/esptool-js/> öffnen
2. Display anstecken, auf **Connect** klicken und den Anschluss wählen
3. Adresse aus der Tabelle eintragen und die passende Datei auswählen
4. **Program** klicken, bis 100 % warten, dann das Kabel kurz abziehen

Findet der Browser kein Gerät: BOOT auf der Rückseite gedrückt halten, kurz RESET drücken, BOOT loslassen.

**Passendes Display:** Guition JC3248W535C (3,5 Zoll, ESP32-S3, 16 MB Flash, 8 MB PSRAM), oft als „diymore ESP32-S3 3,5 Zoll“ verkauft.

## Lizenz

Die Firmware ist für private, nicht kommerzielle Nutzung kostenlos. Weitergeben darfst du sie unverändert und mit Verweis auf die Originalseite. Enthaltene Bibliotheken: [LIZENZEN.txt](LIZENZEN.txt).

---

## English

FilaDock is a spool scale with a touch display. Put a spool on it and it reads the [OpenPrintTag](https://openprinttag.org) in the hub, weighs what is left and writes it back to the tag. The interface can be switched to English.

This repository only holds the compiled firmware. Printed parts, parts list, wiring and assembly are on the [Printables](https://www.printables.com/model/1961554) and [MakerWorld](https://makerworld.com/models/3920398) model pages.

1. Download the file from [**Releases**](../../releases/latest)
2. Open <https://espressif.github.io/esptool-js/> in Chrome or Edge, plug in the display and click **Connect**
3. First install: `…_komplett_0x0.bin` at address `0x0`. Update: `…_update_0x10000.bin` at `0x10000` (keeps your settings)
4. Click **Program**, wait for 100 %, then unplug the cable for a moment

If no device shows up, hold BOOT on the back, tap RESET, release BOOT. The display must be a Guition JC3248W535C with 16 MB flash and 8 MB PSRAM.

Free for private, non-commercial use. Third-party licenses: [LIZENZEN.txt](LIZENZEN.txt).
