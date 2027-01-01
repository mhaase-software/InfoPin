# InfoPin

**Alles im Blick.** · **All in sight.** · mhaase software

[Deutsch](#deutsch) · [English](#english)

![InfoPin auf dem Desktop](bilder/anzeige-dunkel.png) ![InfoPin hell](bilder/anzeige-hell.png)

---

## Deutsch

InfoPin zeigt PC-Daten live auf dem Desktop: Computername, Windows, Laufzeit, Auslastung, freier Platz, IP-Adresse und vieles mehr. Praktisch für den IT-Support, wenn jemand sagt «ich habe ein Problem» und du sofort den Computernamen und die IP siehst.
Die App ist gratis (Freeware), braucht kein Konto und sendet nichts ins Internet.

### Funktionen

- **Über 35 Felder** in sieben Gruppen: System, Benutzer, Auslastung, Laufwerke, Netzwerk, Hardware, Sicherheit (zum Beispiel Computername, Windows-Version, Laufzeit, CPU, RAM, Laufwerke, IP, Gateway, DNS, WLAN, VPN, Akku, Defender, Firewall, BitLocker).
- **Eigene Felder** aus Registry, Textdatei, Umgebungsvariable, PowerShell oder freiem Text, zum Beispiel eine Inventarnummer.
- **Glas-Hintergrund** mit Reglern für Transparenz und Weichzeichnung, 23 Farbpaletten in Hell und Dunkel, Warnungen mit Signalfarbe.
- **Frei gestaltbar:** Grösse an allen Rändern ziehbar, Grösse pro Zeile, Position wählbar, Verhalten bei Win+D.
- Läuft im Infobereich, Start mit Windows, **portabel** ohne Installation und ohne Adminrechte.
- Deutsch und Englisch, Hilfe mit F1.

### Download und Installation

Die aktuelle Version findest du unter **[Releases](../../releases/latest)**:

| Datei | Für wen |
|---|---|
| `InfoPin-Setup-1.2.0.exe` | Normale Installation mit Startmenü-Eintrag (empfohlen) |
| `InfoPin-1.2.0.msi` | Für Firmen und die Verteilung über Intune oder GPO |
| `InfoPin-1.2.0-Portable.zip` | Ohne Installation: entpacken und `InfoPin.exe` starten |

**Voraussetzung:** Windows 10 oder 11 mit .NET Framework 4.8 (in Windows 11 enthalten, bei Windows 10 mit den aktuellen Updates).

Windows SmartScreen kann beim ersten Start warnen, weil die App nicht digital signiert ist. Klicke auf «Weitere Informationen» und dann auf «Trotzdem ausführen». Die SHA-256-Prüfsummen stehen beim Release.

### Datenschutz

InfoPin liest nur Daten deines eigenen PCs und sendet nichts ins Internet. Eigene Felder mit PowerShell führen den Befehl aus, den du selbst einträgst. Einstellungen liegen portabel in `InfoPin.ini` neben der .exe, installiert in `%AppData%\InfoPin`.

---

## English

InfoPin shows live PC data on your desktop: computer name, Windows, uptime, load, free space, IP address and more. Handy for IT support: when someone says "I have a problem" you see the computer name and IP at once.
The app is free (freeware), needs no account and sends nothing to the internet.

### Features

- **Over 35 fields** in seven groups: system, user, load, drives, network, hardware, security (for example computer name, Windows version, uptime, CPU, RAM, drives, IP, gateway, DNS, Wi-Fi, VPN, battery, Defender, firewall, BitLocker).
- **Custom fields** from registry, text file, environment variable, PowerShell or free text, for example an inventory number.
- **Frosted-glass background** with sliders for transparency and blur, 23 colour palettes in light and dark, warnings in a signal colour.
- **Freely adjustable:** resize at every edge, size per row, position of your choice, behaviour on Win+D.
- Runs in the notification area, starts with Windows, **portable** without installation and without admin rights.
- German and English, help with F1.

### Download and installation

Get the latest version under **[Releases](../../releases/latest)**:

| File | For |
|---|---|
| `InfoPin-Setup-1.2.0.exe` | Normal installation with Start menu entry (recommended) |
| `InfoPin-1.2.0.msi` | Companies, deployment via Intune or GPO |
| `InfoPin-1.2.0-Portable.zip` | No installation: unzip and run `InfoPin.exe` |

**Requirements:** Windows 10 or 11 with .NET Framework 4.8 (included in Windows 11, and in Windows 10 with current updates).

Windows SmartScreen may warn on first start because the app is not digitally signed. Click "More info", then "Run anyway". The SHA-256 checksums are listed with the release.

### Privacy

InfoPin only reads data of your own PC and sends nothing to the internet. Custom fields with PowerShell run the command you enter yourself. Settings are stored in `InfoPin.ini` next to the .exe (portable) or in `%AppData%\InfoPin` (installed).

---

Freeware · [Lizenz / License](LICENSE.md) · © Michael Haase · mhaase software · [mhaase.ch](https://mhaase.ch) · [♥ Unterstützen / Support](https://ko-fi.com/mhaase)
