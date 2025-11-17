# 🎮 50 C# Projekte für Fortgeschrittene – MVC (Konsole)

Eine moderne MVC-Konsolenanwendung basierend auf den  
**„50 C# Fortgeschrittenen Aufgaben / Projekten“**.

Die Anwendung zeigt alle 50 Projekte im Terminal als Menü an – inklusive:
- Projekt-Nr.  
- Level (1–5)  
- Kategorie  
- Kurzbeschreibung  
- Lösungscode (falls vorhanden)  
- Ausführbare Implementierung  

Derzeit vollständig implementiert:
- **Projekt 1 – Schere-Stein-Papier**
- **Projekt 2 – Zahlenraten Advanced**

Alle Projekte 3–50 sind vorbereitet, aber noch **Platzhalter** (Stubs).

---

# ▶️ Wie starte ich das Projekt?

**1. Repository klonen**

```bash
git clone https://github.com/Emu77/Uebungsaufgaben_Fortgeschritten_MVC.git
```

**2. Ins Projekt wechseln**

```bash
cd Uebungsaufgaben_Fortgeschritten_MVC
```

**3. Build ausführen**

```bash
dotnet build
```

**4. Programm starten**

```bash
dotnet run
```

---

# 📌 Überblick: 50 Projekte

| Nr. | Titel | Status |
|----|-------|--------|
| 1 | Schere-Stein-Papier | ✅ Fertig |
| 2 | Zahlenraten Advanced | ✅ Fertig |
| 3–50 | Diverse Spiele, Tools, Simulationen | ⏳ Platzhalter |

---

# 🧱 MVC-Struktur

```text
Uebungsaufgaben_Fortgeschritten_MVC/
│ Program.cs
│ README.md
│
├── Controllers/
│     └── AdvancedTaskController.cs
│
├── Models/
│     └── AdvancedTaskModel.cs
│
└── Views/
      ├── MenuView.cs
      └── TaskView.cs
```

---

# 🚀 Features

### ✔ MVC Terminal GUI  
Saubere Trennung von Model, View, Controller.

### ✔ Lösungscode-Anzeige  
Bevor ein Projekt läuft, wird der zugehörige Code angezeigt.

### ✔ Erweiterbar  
Alle Projekte sind bereits im Menü vorhanden und können direkt ergänzt werden.

---

# 🧩 Implementierte Projekte

## 1️⃣ Schere-Stein-Papier
- Best-of-X Modus  
- Zufällige KI  
- Ergebnislogik  
- Rundenstatistik  
- Lösungscode im Terminal  

## 2️⃣ Zahlenraten Advanced
- Leicht / Normal / Schwer  
- „Heiß/Kalt“-Hinweise  
- Highscore-File `highscore_p02.txt`  
- schöne Fortschrittslogik  
- Lösungscode im Terminal  

---

# 🏗 Weitere Projekte (noch Platzhalter)

Beispiele:

- Hangman  
- Escape Room  
- Blackjack  
- Tetris  
- Snake  
- Minesweeper  
- 2048  
- Vier Gewinnt  
- Rogue-like Dungeon  
- … und viele mehr  

Alle Methoden P03() bis P50() existieren bereits als Stubs.

---

# 🤝 Mitwirken

Dieses Projekt ist bewusst modular aufgebaut – du kannst nach Belieben:

- Projekte ausprogrammieren  
- Lösungscode-Einträge ergänzen  
- neue Features hinzufügen  

---

# 📜 Lizenz

MIT License

---

Viel Spaß beim Programmieren! 🚀
