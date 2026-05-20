# Tagesbericht: 20.05.2026

**Techniker:** CyberFelix  
**Fokus heute:** Aufbau der lokalen Admin-Werkbank, OpSec, GitHub-Anbindung & CLI-Grundlagen  

---

## 📅 Erreichte Meilensteine heute

### 1. Einrichtung der lokalen Werkbank
* **VS Code** als primärer Code-Editor installiert und erfolgreich als Standard-Editor für Git konfiguriert.
* **Obsidian** für das "Second Brain" eingerichtet und eine saubere 3-Ordner-Struktur aufgebaut (`01_Daily_Notes`, `02_Lab_Logs`, `03_Projects`).

### 2. Operational Security (OpSec) & Privatsphäre
* Lokalen, verschlüsselten Passwort-Tresor mit **KeePassXC** erstellt und ein starkes Master-Passwort generiert.
* Eine neue, verschlüsselte administrative E-Mail-Adresse bei **ProtonMail** (`cyberfelix.lab@proton.me`) angelegt.
* Die Recovery Phrase von ProtonMail sicher im KeePassXC-Tresor verwahrt und unverschlüsselte PDFs vom System gelöscht.

### 3. Fehleranalyse & Troubleshooting (Lab Log)
* Das Problem mit der fehlenden Systemdatei beim Start von KeePassXC wurde im Logblock [[2026-05-20_KeePassXC-Troubleshooting|KeePassXC-Troubleshooting]] detailliert dokumentiert und über die Installation der Microsoft Visual C++ Laufzeitumgebungen gelöst.

### 4. Git-Infrastruktur & GitHub-Anbindung
* Lokales Git-Repository im Ordner `cyber-portfolio` initialisiert.
* Globale Git-Identität auf das professionelle Pseudonym `CyberFelix` und die Labor-E-Mail umgestellt.
* Ein modernes kryptografisches **SSH-Schlüsselpaar (Ed25519)** generiert und den Public Key auf GitHub hinterlegt.
* Das allererste lokale Commit durchgeführt und erfolgreich über die sichere SSH-Verbindung auf das GitHub-Repository `CyberFelix-Dev/cyber-portfolio` hochgeladen.
* Weiterbildung: Das Video *"A brief introduction to Git for beginners"* geschaut, um die Konzepte von Staging Area, Commits und Pushes visuell zu verstehen.

### 5. CLI-Grundlagen & Terminal-Navigation
* Grundlagen der Navigation im **CLI (Command Line Interface)** gelernt und im Projektordner [[Projekt_CLI-Grundlagen|Projekt_CLI-Grundlagen]] festgehalten.
* Praktische Übungen in der Windows PowerShell zur Navigation mit `ls` (Inhalt auflisten), `cd ..` (eine Ebene nach oben) und `cd [Ordner]` (Unterordner öffnen) erfolgreich absolviert.

---

## 📝 Fazit & Ausblick
Der erste Tag war ein voller Erfolg. Die komplette administrative Werkbank läuft stabil, die Cloud-Anbindung steht über sichere SSH-Schlüssel, und die ersten Schritte im Terminal wurden gemeistert. Alle Daten sind sauber im persönlichen Wiki vernetzt.

**Nächster Fokus:** Vertiefung der Linux-Kommandos und Start des ersten echten Skript-Projekts.