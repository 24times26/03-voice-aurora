# 🌌 Voice Aurora

**Tür 3** im App-Adventskalender [24times26](https://github.com/24times26/mng-overview) · Donnerstag, 3. Dezember 2026 · Art

> Deine Stimme malt Nordlichter.

## MVP / PoC

- [x] Start-Knopf mit Mikrofon-Freigabe
- [x] FFT über AnalyserNode
- [x] Polarlicht-Vorhänge (Shader oder Canvas): Tonhöhe = Farbe, Lautstärke = Höhe und Helligkeit
- [x] Sternenhimmel und Bergsilhouette
- [x] Screenshot-Knopf

**Fertig, wenn** Summen und Singen erzeugen sichtbar wechselnde Polarlichter.

## Optionale Ziel-Funktionen

- [ ] 10-s-Videoaufnahme (MediaRecorder)
- [ ] Farbpaletten
- [ ] Musikdatei statt Mikrofon
- [ ] Ruhemodus mit Atemführung

## Rahmen

- Eine einzelne `index.html`, kein Build-Schritt, läuft im Handy-Browser
- Daten nur lokal (localStorage oder URL), kein Login, kein eigener Server
- Max. 2h aktives Prompting · geschätzt 1h
- Technik: mic · Risiko: Shader-Tuning
- Ähnlichster bekannter Titel: 40% iTunes-Visualizer

## Bauen

Den Inhalt von [`PROMPT.md`](PROMPT.md) in Claude, ChatGPT oder ein anderes Modell geben und das Ergebnis als `index.html` speichern.

## Log

- Modell(e): von Hand implementiert (Vibe Code, mistral-large-4-0) auf Basis von PROMPT.md
- Aktive Prompting-Zeit: 1 Prompt (PROMPT.md), Umsetzung ohne weiteres Prompting
- Von Hand korrigiert: nein – komplette Datei manuell geschrieben
- Bester Prompt: PROMPT.md
- Link: https://24times26.github.io/03-voice-aurora/
