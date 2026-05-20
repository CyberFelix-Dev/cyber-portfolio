# Lab Log: KeePassXC startet nicht (MSVCP140.dll Fehler)

**Datum:** 20.05.2026  
**Techniker:** CyberFelix  

## Problembeschreibung
Nach der Installation von KeePassXC auf dem Windows-Laptop startete die Anwendung weder über das Desktop-Symbol noch direkt über die PowerShell. Es wurde keine Fehlermeldung auf dem Bildschirm angezeigt.

## Fehleranalyse
Über die Windows-Ereignisanzeige (Windows-Protokolle -> Anwendung) wurde der Absturz analysiert. 
* **Fehlerhafter Prozess:** `keepassxc.exe`
* **Fehlerhaftes Modul:** `MSVCP140.dll`
* **Ausnahmecode:** `0xc0000005` (Access Violation / Zugriffsverletzung)

Die Datei `MSVCP140.dll` gehört zu den Microsoft Visual C++ Laufzeitumgebungen und war auf dem System entweder fehlerhaft oder veraltet.

## Lösung
1. Download des aktuellen "Visual C++ Redistributable" Pakets (`vc_redist.x64.exe`) direkt von der offiziellen Microsoft-Webseite.
2. Installation der Laufzeitumgebungen.
3. Ergebnis: KeePassXC startet danach einwandfrei.