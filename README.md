# Typing-Tutor-Game
An arcade-style typing game built with Python and Pygame. Words fall from the top of the screen and you race to type them before they hit the bottom. The game dynamically speeds up, avoids overlapping spawns for readability, and unlocks a Level 2 word set after you clear 40 words—
Typing Tutor 🎮⌨️

An arcade-style typing game built with Python and Pygame. Words fall from the top of the screen, and your goal is to type them before they hit the bottom. The game speeds up over time and unlocks a Level 2 stage with new words after you clear 40.

📸 Features

Falling Words – dynamic spawning with anti-overlap logic

Progressive Difficulty – words fall faster every 20 seconds

Level 2 Unlock – new word set & “Level 2” overlay after 40 clears

Main Menu & Game Over Screens – spacebar to start or replay, ESC to quit

Typing Buffer – supports live typing, backspace, and reset on Enter

Scoring – tracks and displays final score at game end

🛠️ Tech Stack

Language: Python 3.x

Library: Pygame

🚀 Installation

Clone the repo:

git clone https://github.com/yourusername/typing-tutor.git
cd typing-tutor


Install requirements:

pip install pygame


Run the game:

python typing_tutor.py

🎮 Controls

Spacebar → Start game / Restart after Game Over

ESC → Quit game

Type words → Remove falling words before they reach the bottom

Backspace → Delete last character

Enter → Clear typed text

📂 Project Structure
typing-tutor/
│── images/
│   └── background/main_menu.png   # Optional background image
│── typing_tutor.py                # Main game code
│── README.md                      # This file

📈 Roadmap / Future Ideas

 Add multiple levels with unique word lists

 Save high scores locally

 Add sound effects for typing & level up

 Implement difficulty modes (Easy, Medium, Hard)

 Add GUI settings menu
