# 🐉 PyCon Africa Game Workshop

Welcome to the **PyCon Africa 2025 “Feed the Dragon” Game Development Workshop!** 🎮  

This repository contains all the materials you’ll need to follow along and build your very own Pygame project from scratch — starting with the basics of drawing and movement, and ending with a fully functional arcade-style game called **Feed the Dragon**.

---

## 🧠 What You’ll Learn

By the end of this workshop, you’ll understand how to:

- Set up and structure a Pygame project  
- Display images, handle keyboard input, and play sounds  
- Detect collisions between sprites  
- Manage score, lives, and increasing difficulty  
- Add restart logic and complete a game loop  

No prior game development experience required — just a basic understanding of Python and curiosity to learn by doing.

---

## 🗂️ Repository Structure

Here’s how the repository is organized:

pycon-africa-game/
│
├── basics_py/
│ ├── basic_tutorial_assets/
│ │ ├── player.png
│ │ ├── coin.png
│ │ ├── background.png
│ │ ├── sound_effects/
│ │ │ └── (music, sound fx, etc.)
│ │ └── fonts/
│ │ └── (tutorial fonts)
│ │
│ └── basic_tutorial.py # The intro lesson code
│
├── feed_the_dragon/
│ ├── assets/
│ │ ├── dragon.png
│ │ ├── coin.png
│ │ ├── fireball.png
│ │ ├── sounds/
│ │ │ ├── background_music.wav
│ │ │ ├── coin_collect.wav
│ │ │ └── miss.wav
│ │ └── fonts/
│ │ └── arcade_font.ttf
│ │
│ └── feed_the_dragon.py # The complete final game
│
└── README.md # You are here

---

### 🪄 Folder Overview

- **`basics_py/`** – The first section of the workshop.  
  Learn how to:
  - Set up a Pygame window  
  - Draw shapes and images  
  - Move a player sprite  
  - Handle input and collisions  

- **`basic_tutorial_assets/`** – Images, sounds, and fonts used for the beginner tutorial.

- **`feed_the_dragon/`** – The final version of the project where you’ll combine everything learned to build the *Feed the Dragon* game.

- **`feed_the_dragon/assets/`** – All art, sound, and font files required to run the final game.

---

## ⚙️ Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<yourusername>/pycon-africa-game.git
cd pycon-africa-game
```

### 2. Set up a virtual environment

```bash
python -m venv venv
source venv/bin/activate  # Mac/Linux
venv\Scripts\activate     # Windows
```

### 3. Install dependencies

```bash
pip install pygame
```

### 4. Go through the tutorial

```bash
cd basics_py
```

Once you’re comfortable with the basics, move on to the full game!

```bash
cd ../feed_the_dragon
python feed_the_dragon.py
```

## 🕹️ Gameplay Overview

Feed the Dragon is a simple reflex-based arcade game.
Use the arrow keys to move the dragon up and down and catch coins to earn points.

Action	Key
Move Up	⬆️ Arrow Up
Move Down	⬇️ Arrow Down
Quit Game	❌ Close Window
💥 Game Rules

You start with 3 lives.

Each missed coin costs a life.

Coins move faster as your score increases.

When your lives reach zero, you’ll see Game Over — press any key to restart.

## 💬 Credits & Acknowledgments

This workshop was created for PyCon Africa 2025 by Kudzayi Bamhare, inspired by ["The Art of Doing: Video Game Creation With Python and Pygame"](https://www.udemy.com/course/the-art-of-doing-video-game-creation-with-python-and-pygame/?couponCode=MT251006G1) course on Udemy by Michael Eramo. Special thanks to the Python community in Africa for continuously fostering creativity, collaboration, and inclusion in tech.


