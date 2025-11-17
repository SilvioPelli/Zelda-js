📘 Zelda-Dungeon Crawler (JavaScript)

Ein kleines Dungeon-Crawler-Spiel inspiriert von The Legend of Zelda, entwickelt mit Vanilla JavaScript, HTML und CSS.
Dieses Projekt basiert auf einem YouTube-Tutorial von Ania Kubów (kubowania) und wurde von mir erweitert und angepasst (z. B. zusätzliche Level).



🎮 Über das Spiel

Du steuerst Link durch klassische, pixelige Dungeon-Räume voller Gegner.
Besiege Slicers und Skeletors, weiche Hindernissen aus und erreiche den Ausgang, um ins nächste Level aufzusteigen.



✨ Features

Klassische Dungeon-Erkundung mit Wänden, Türen und Deko-Objekten

Zwei Gegnertypen:

Slicer – bewegen sich horizontal

Skeletor – bewegen sich vertikal, ändern zufällig die Richtung

Angriffssystem mit kaboom-Animation

Kollisionserkennung für Spieler, Gegner und Wände

Mehrere Level (inkl. eigens hinzugefügter neuer Level)

Fortschrittssystem: Besiege alle Gegner → Levelaufstieg

Score-Tracking

Flüssige Animationen per requestAnimationFrame



🎯 Steuerung
Taste	Aktion
Pfeiltasten	Link bewegen
Leertaste	Angriff in Blickrichtung


🕹️ Ziel

Navigiere durch den Dungeon

Besiege alle Gegner im Raum

Benutze anschließend Türen oder Treppen, um ins nächste Level zu gelangen

Berührst du einen Gegner → Game Over



🚀 Installation & Start

Voraussetzungen

Ein moderner Browser (Chrome, Firefox, Edge, Safari)

Keine Abhängigkeiten, kein Build-System notwendig

Start

Projekt herunterladen oder klonen:

git clone <dein-repo-link>


Ordner öffnen:

cd zelda-js


Spiel starten:

Doppelklick auf index.html
oder

im Terminal:

open index.html



📁 Projektstruktur
zelda-js/
├── index.html          # Hauptdatei
├── app.js              # Spielmechanik, Logik, Bewegungen
├── style.css           # Styles, Sprites, Animationen
├── images/             # Pixel-Art-Sprites & Tiles
└── README.md



🛠️ Technische Details

Vanilla JavaScript (ES6+)

HTML5 DOM-Manipulation

CSS3 Pixel-Art Styling

Grid-basiertes Movement (10 × 9 Tiles)

Delta-Time-basierte Gegnerbewegung

Charakterbasierte Kartenkodierung (im maps-Array)


Kartencodierung

Zeichen	Bedeutung
y,w,x,z	Ecken
a,b	Seitenwände
c,d	obere/untere Wände
%	Tür links
^	Tür oben
$	Treppe (Levelexit)
)	Laterne
(	Feuer-Topf
*	Slicer Gegner
}	Skeletor Gegner
(Leer)	begehbarer Boden



🧩 Eigene Erweiterungen

Ich habe das Originalprojekt erweitert um:

✔️ 2 zusätzliche, selbst erstellte Level

✔️ leicht angepasste Balancing-Elemente

✔️ Modernisiertes deutsches README

(Weitere Erweiterungen folgen ggf.)




🎨 Anpassungsmöglichkeiten

Du kannst das Spiel einfach erweitern:

Neue Level → maps-Array erweitern

Gegnergeschwindigkeit modifizieren

Eigene Sprites in den images/-Ordner legen

Neue Gegnertypen hinzufügen

Spielregeln anpassen (z. B. Trefferpunkte, Power-Ups, Boss-Räume)

Wenn du willst, kann ich dir beim Design neuer Level helfen.




🤝 Credits

Originalprojekt & Tutorial von
Ania Kubów – @kubowania

Dieses Repository basiert auf ihrem Tutorial und enthält eigene Erweiterungen.


📝 Lizenz

Dieses Projekt enthält die Lizenzbestimmungen des Originalprojekts:

MIT License

Hippocratic License 3.0 + AI Training Addendum

⚠️ Der Code darf nicht zum Trainieren, Fine-Tunen oder Evaluieren von KI-Modellen genutzt werden (laut Original-Lizenz).

🏁 Viel Spaß beim Spielen!

Wenn du Feedback, Bugs oder Verbesserungsvorschläge hast – gerne melden!



🏴󠁧󠁢󠁥󠁮󠁧󠁿 English

📘 Zelda Dungeon Crawler (JavaScript)

A small dungeon crawler game inspired by The Legend of Zelda, built with Vanilla JavaScript, HTML, and CSS.
This project is based on a YouTube tutorial by Ania Kubów (kubowania) and has been extended with additional levels and enhancements.

🎮 About the Game

Control Link through classic pixel-style dungeon rooms filled with enemies.
Defeat Slicers and Skeletors, avoid obstacles, and reach the exit to progress to the next level.



✨ Features

Classic dungeon exploration with walls, doors, and decorative elements

Two enemy types:

Slicer – moves horizontally

Skeletor – moves vertically and randomly changes direction

Attack system with kaboom animation

Collision detection for player, enemies, and walls

Multiple levels (including additional levels created by me)

Score tracking

Smooth animations using requestAnimationFrame


🎯 Controls
Key	Action
Arrow Keys	Move Link
Space	Attack in facing direction


🕹️ Objective

Navigate through the dungeon

Defeat all enemies in the room

Use doors or stairs to progress to the next level

Touching an enemy results in Game Over



🚀 Installation & Start
Prerequisites

Modern browser (Chrome, Firefox, Edge, Safari)

No dependencies or build tools required

Start

Clone the repository:

git clone <your-repo-link>


Open the project folder:

cd zelda-js


Start the game:

Double-click index.html
or in terminal:

open index.html

📁 Project Structure
zelda-js/
├── index.html          # Main HTML file
├── app.js              # Game mechanics and logic
├── style.css           # Styles, sprites, and animations
├── images/             # Pixel-art sprites and tiles
└── README.md



🛠️ Technical Details

Vanilla JavaScript (ES6+)

HTML5 DOM manipulation

CSS3 pixel-art styling

Grid-based movement (10 × 9 tiles)

Delta-time-based enemy movement

Character-based map encoding (maps array)

Map Encoding
Character	Meaning
y,w,x,z	Corners
a,b	Side walls
c,d	Top/bottom walls
%	Left door
^	Top door
$	Stairs (level exit)
)	Lantern
(	Fire-pot
*	Slicer enemy
}	Skeletor enemy
(space)	Walkable area


🧩 My Extensions

This repository extends the original tutorial by adding:

✔️ 2 additional balanced levels

✔️ Slightly adjusted game balancing

✔️ English README



🎨 Customization

You can easily modify or extend the game:

Add new levels → extend the maps array

Adjust enemy speed

Replace sprites in the images/ folder

Add new enemy types

Modify game rules (e.g., health points, power-ups, boss rooms)


🤝 Credits

Original project & tutorial by Ania Kubów – @kubowania

This repository is based on her tutorial and contains my own enhancements.

📝 License

This project includes the original license terms:

MIT License

Hippocratic License 3.0 + AI Training Addendum

⚠️ The code may not be used to train, fine-tune, or evaluate AI models (per the original license).

🏁 Have fun playing!

Feel free to report bugs, give feedback, or suggest improvements.# Zelda-js
