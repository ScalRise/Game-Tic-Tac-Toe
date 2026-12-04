# Tic-Tac-Toe (C# Windows Forms)

Eine klassische Desktop-Umsetzung des Spiels **Tic-Tac-Toe** für zwei Personen, entwickelt in C# mit **Windows Forms** und dem **.NET Framework 4.7.2**.

## Features

- **Individuelle Spielernamen:** Vor dem Spielstart können eigene Namen für beide Teilnehmenden eingegeben werden.
- **Farbcodierte Symbole:** Spieler 1 spielt mit einem roten **X**, Spieler 2 mit einem blauen **O**.
- **Live-Statusanzeige:** Zeigt jederzeit an, wer gerade am Zug ist, sowie das Endergebnis (Sieg oder Unentschieden).
- **Gewinn-Hervorhebung:** Bei einem Sieg werden die drei gewonnenen Felder automatisch in einer aufgehellten Variante der jeweiligen Spielerfarbe eingefärbt und das Spielfeld gesperrt.

## Voraussetzungen

- **Betriebssystem:** Windows
- **IDE:** Visual Studio (z. B. Visual Studio 2022)
- **Framework:** .NET Framework 4.7.2

## Installation & Start

1. Repository klonen:
   ```bash
   git clone https://github.com
   cd Game-Tic-Tac-Toe
   ```

2. Die Projektmappe `TTT.sln` in Visual Studio öffnen.
3. Projekt erstellen (`Strg + Umschalt + B`) und mit `F5` starten.

## Spielablauf

1. Nach dem Programmstart auf **Starten** klicken, um die Textfelder für die Spielernamen einzublenden.
2. Namen für **Spieler 1** und **Spieler 2** eintragen und erneut auf **Starten** klicken, um das 3×3-Spielfeld zu öffnen.
3. Abwechselnd auf freie Felder klicken, um **X** bzw. **O** zu setzen.
4. Wer zuerst drei eigene Symbole horizontal, vertikal oder diagonal in eine Reihe bringt, gewinnt die Runde.

## Projektstruktur

```text
├── TTT.sln                     # Visual Studio Projektmappe
├── .gitignore                  # Git-Ignore-Regeln für Visual Studio
├── .gitattributes              # Git-Konfiguration für Zeilenenden
└── TTT/
    ├── TTT.csproj              # C#-Projektdatei (.NET Framework 4.7.2)
    ├── App.config              # Laufzeitkonfiguration
    ├── Program.cs              # Einstiegspunkt der Anwendung
    ├── Spieler.cs              # Datenklasse für Name, Symbol und Farbe
    ├── Form1.cs                # Spiellogik und Event-Handling
    ├── Form1.Designer.cs       # UI-Layout und Steuerelemente
    └── Form1.resx              # Formular-Ressourcen
```
