# Teacher Notes: Feed The Dragon

## **🎮 *Feed the Dragon* — Section 1: Game Setup & Initialisation**

### **1\. Concept Overview**

This section introduces participants to setting up their first complete Pygame project — **Feed the Dragon**.  
 The focus is on:

* Creating a proper project folder structure for assets (images, sounds, fonts).

* Initialising Pygame and creating a display window.

* Setting up foundational constants and variables like **FPS**, **player lives**, **velocities**, and **colours**.

* Rendering text to create a **Heads-Up Display (HUD)** for score, title, and lives.

By the end, learners will understand how to:

* Initialise a game environment.

* Create a game loop that keeps the window running.

* Prepare all base elements (fonts, colours, text surfaces) before gameplay begins.

---

### **2\. Code Walkthrough**

#### **Import and Initialisation**

`import pygame, random`

`# Initialise pygame`  
`pygame.init()`

* Import both **pygame** and **random** (for future use).

* Always call `pygame.init()` before using any of its modules.

#### **Create Display Surface**

`WINDOW_WIDTH = 1000`  
`WINDOW_HEIGHT = 400`  
`display_surface = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))`  
`pygame.display.set_caption("Feed the Dragon")`

* Define the window dimensions.

* Create the game window using `pygame.display.set_mode()`.

* Give your window a title with `pygame.display.set_caption()`.

**Tip:** Keep window sizes manageable for live demos — 1000x400 gives enough width for horizontal movement.

---

#### **Main Game Loop Structure**

`running = True`  
`while running:`  
    `for event in pygame.event.get():`  
        `if event.type == pygame.QUIT:`  
            `running = False`  
`pygame.quit()`

* Establishes the **game loop**, which runs continuously until the player quits the game.

* Uses the event queue to check for a quit event (`pygame.QUIT`).

* Calls `pygame.quit()` to safely close all initialised modules.

🟩 **Key Concept:** The **game loop** is the heartbeat of every Pygame project — input, updates, and drawing all happen here.

---

#### **Game Setup Outline**

Before adding logic, we predefine placeholders for upcoming assets:

`# Set FPS and clock`  
`# Set game values`  
`# Set colours`  
`# Set fonts`  
`# Set text`  
`# Set sounds and music`  
`# Set images`

This structured layout helps beginners visualise the major systems of a game.

---

#### **Set FPS and Clock**

`FPS = 60`  
`clock = pygame.time.Clock()`

* `FPS` controls how many times per second the game loop runs.

* `pygame.time.Clock()` helps synchronize that rate.

🕒 **Why it matters:** Keeping FPS consistent ensures smooth gameplay across different machines.

---

#### **Define Game Values**

`PLAYER_STARTING_LIVES = 5`  
`PLAYER_VELOCITY = 10`  
`COIN_STARTING_VELOCITY = 10`  
`COIN_ACCELERATION = 0.5`  
`BUFFER_DISTANCE = 100`

`score = 0`  
`player_lives = PLAYER_STARTING_LIVES`  
`coin_velocity = COIN_STARTING_VELOCITY`

* **Constants** like starting lives and speeds make it easy to tweak difficulty later.

* **`BUFFER_DISTANCE`** delays the coin’s re-entry after it leaves the screen, keeping gameplay fair.

🧠 **Concept link:** This introduces the **game state variables** — values that change during play but reset when restarting.

---

#### **Define Colors**

`GREEN = (0, 255, 0)`  
`DARKGREEN = (10, 50, 10)`  
`WHITE = (255, 255, 255)`  
`BLACK = (0, 0, 0)`

* Simple RGB tuples for visual consistency.

* Standard color scheme: Green tones for game text, white/black for contrast.

---

#### **Load Fonts**

`font = pygame.font.Font('assets/AttackGraffiti.ttf', 32)`

* Loads a custom font for stylised text.

* Alternatively, system fonts can be used via `pygame.font.SysFont()`.

🗒️ **Note:** Ensure the font file is in the same directory or provide a correct relative path.

---

#### **Render Text (HUD Elements)**

##### **Score**

`score_text = font.render("Score: " + str(score), True, GREEN, DARKGREEN)`  
`score_rect = score_text.get_rect()`  
`score_rect.topleft = (10, 10)`

* Displays the player’s current score at the **top-left corner**.

* `font.render()` creates a surface with text, color, and optional background.

##### **Title**

`title_text = font.render("Feed the Dragon", True, GREEN, WHITE)`  
`title_rect = title_text.get_rect()`  
`title_rect.centerx = WINDOW_WIDTH // 2`  
`title_rect.y = 10`

* Centered at the top, providing clear branding.

##### **Lives**

`lives_text = font.render("Lives: " + str(player_lives), True, GREEN, DARKGREEN)`  
`lives_rect = lives_text.get_rect()`  
`lives_rect.topright = (WINDOW_WIDTH - 10, 10)`

* Aligns the player’s lives display on the **top-right corner**.

🧩 **HUD Layout Concept:**  
 Left → Score | Center → Title | Right → Lives  
 This gives a balanced, easy-to-read interface.

---

### **3\. Teaching Tips**

* Emphasize **modular structure** — each section (fonts, text, sounds) should be grouped for readability.

* Show how **constants** make games easier to adjust (e.g., tweak `PLAYER_VELOCITY` live).

* Run the game periodically to keep participants motivated — even seeing a blank window is progress\!

* If assets fail to load, check file paths and capitalization — common beginner issue.

* Point out that `pygame.quit()` is essential to avoid runtime errors when closing the window.

---

### **4\. Optional Pop Quiz Questions**

1. What is the purpose of `pygame.init()`?

2. What happens if you don’t include `pygame.quit()` at the end?

3. Why do we define constants like `PLAYER_VELOCITY` instead of hardcoding values?

4. What are the four main parts of the HUD we just set up?

5. How does `pygame.time.Clock()` help manage game performance?

## **🎮 Feed the Dragon – Part 2: Setting Up Text, Sounds, and Images**

---

### **🧠 Concept Overview**

In this section, you’ll extend the foundational setup of your *Feed the Dragon* game by:

* Adding **Game Over** and **Continue** text elements.

* Loading **sound effects** and **background music**.

* Loading and positioning **images** (player and coin).

* Drawing the **HUD (Heads-Up Display)** and separating it from the game area with a line.

* Rendering your assets onto the screen for the first time.

This section essentially completes your **game setup phase** before introducing gameplay mechanics.

---

### **💻 Code Walkthrough**

#### **1\. Adding Game Over and Continue Text**

We use the same font from earlier to render new text surfaces for “GAME OVER” and “PRESS ANY KEY TO PLAY AGAIN”.

`# Game over text`  
`game_over_text = font.render('GAME OVER', True, GREEN, DARK_GREEN)`  
`game_over_rect = game_over_text.get_rect()`  
`game_over_rect.center = (window_width // 2, window_height // 2)`

`# Continue text`  
`continue_text = font.render('Press any key to play again', True, GREEN, DARK_GREEN)`  
`continue_rect = continue_text.get_rect()`  
`continue_rect.center = (window_width // 2, window_height // 2 + 32)`

📝 **Teaching Tip:**  
 Emphasize how `get_rect()` helps position text precisely on screen, using attributes like `.center`.  
 You can mention that these will only appear *after* the game ends, so they’re defined now but not yet used.

---

#### **2\. Loading Sound Effects and Music**

We add two sound effects for gameplay feedback and one looping background track.

`# Sound effects`  
`coin_sound = pygame.mixer.Sound('coin_sound.wav')`  
`miss_sound = pygame.mixer.Sound('miss_sound.wav')`  
`miss_sound.set_volume(0.1)  # Reduce volume for softer sound`

`# Background music`  
`pygame.mixer.music.load('feed_the_dragon_background_music.wav')`

📝 **Teaching Tip:**  
 Explain the difference between:

* `pygame.mixer.Sound()` → individual short sounds (e.g., coin, miss)

* `pygame.mixer.music` → background music (long, continuous loop)

Optional pop quiz question:

❓ *What’s the difference between `pygame.mixer.Sound()` and `pygame.mixer.music.load()`?*

---

#### **3\. Loading Images and Setting Positions**

We bring in two main sprites: the **dragon (player)** and the **coin**.

`# Player image`  
`player_image = pygame.image.load('dragon_right.png')`  
`player_rect = player_image.get_rect()`  
`player_rect.left = 32`  
`player_rect.centery = window_height // 2`

`# Coin image`  
`coin_image = pygame.image.load('coin.png')`  
`coin_rect = coin_image.get_rect()`  
`coin_rect.x = window_width + buffer_distance`  
`coin_rect.y = random.randint(64, window_height - 32)`

🧩 **Key Points to Explain:**

* The **dragon** is positioned on the left side, centered vertically.

* The **coin** starts *off-screen* to the right, then moves left.

* We use `random.randint()` to randomize the coin’s vertical position, giving variety to gameplay.

* The number `64` ensures the coin doesn’t overlap the HUD at the top.

Optional pop quiz question:

❓ *Why do we add `buffer_distance` to the coin’s X position when placing it off-screen?*

---

#### **4\. Displaying the HUD and Assets**

Inside the **game loop**, we draw everything to the screen in this order:

1. Fill the background

2. Draw the HUD (score, title, lives)

3. Draw a separating line

4. Draw the player and coin

5. Update the display

`# Fill background`  
`display_surface.fill(BLACK)`

`# Draw HUD`  
`display_surface.blit(score_text, score_rect)`  
`display_surface.blit(title_text, title_rect)`  
`display_surface.blit(lives_text, lives_rect)`

`# Draw separating line between HUD and game area`  
`pygame.draw.line(display_surface, WHITE, (0, 64), (window_width, 64), 2)`

`# Draw player and coin`  
`display_surface.blit(player_image, player_rect)`  
`display_surface.blit(coin_image, coin_rect)`

`# Update display and tick clock`  
`pygame.display.update()`  
`clock.tick(FPS)`

📝 **Teaching Tip:**  
 Stress the **drawing order** — background first, then HUD, then gameplay elements.  
 Also point out that forgetting to call `pygame.display.update()` is a common beginner mistake\!

Optional pop quiz question:

❓ *Why do we need to call `pygame.display.update()` after blitting elements to the screen?*

---

### **⚙️ Summary**

By the end of this section:

* You’ve fully set up all your **visual and audio assets**.

* The **HUD** and **game window** are ready.

* You can see your **dragon** and **coin** rendered (even if the coin is off-screen for now).

* The game is visually complete and ready for adding **game logic** in the next step.

## **🎮 Section 3: Core Gameplay Logic**

### **🧭 Concept Overview**

In this part of the workshop, we implement the **main gameplay mechanics** that bring *Feed the Dragon* to life. Students will learn how to:

1. Control the player’s movement (dragon moves up and down).

2. Animate the coin moving across the screen.

3. Detect when the player collects or misses coins.

4. Update the score, lives, and HUD in real time.

5. Add looping background music.

This section reinforces **continuous input handling**, **collision detection**, and **state updates**—fundamental to all games built with Pygame.

---

### **💻 Code Walkthrough**

#### **1\. Background Music**

We start the music loop as soon as the game loop begins:

`pygame.mixer.music.play(-1, 0.0)`

* `-1` means loop indefinitely.

* `0.0` means start at the beginning.  
   This ensures our game has continuous background music.

🧠 **Teaching tip:**  
 Explain how `pygame.mixer` separates *music* (long tracks) from *sounds* (short effects).

---

#### **2\. Player Movement**

The dragon only moves **up and down**, restricted between the HUD and bottom edge.

`keys = pygame.key.get_pressed()`

`# Move up`  
`if keys[pygame.K_UP] and player_rect.top > 64:`  
    `player_rect.y -= player_velocity`

`# Move down`  
`if keys[pygame.K_DOWN] and player_rect.bottom < WINDOW_HEIGHT:`  
    `player_rect.y += player_velocity`

* `pygame.key.get_pressed()` returns a list of all keys currently being held down.

* This enables **smooth, continuous motion** rather than step-based movement.

* The checks prevent the dragon from moving into the top HUD or off-screen.

🧠 **Teaching tip:**  
 Clarify the difference between:

* **Event-based input** (`KEYDOWN`, `KEYUP`) → detects key *presses/releases*.

* **State-based input** (`get_pressed()`) → detects if a key *is being held down*.

---

#### **3\. Moving the Coin**

We move the coin **leftwards** continuously and handle when it goes off-screen.

`if coin_rect.x < 0:`  
    `# Missed coin`  
    `player_lives -= 1`  
    `miss_sound.play()`

    `# Reposition the coin off the right side of the screen`  
    `coin_rect.x = WINDOW_WIDTH + BUFFER_DISTANCE`  
    `coin_rect.y = random.randint(64, WINDOW_HEIGHT - 32)`  
`else:`  
    `# Move the coin left`  
    `coin_rect.x -= coin_velocity`

* When a coin exits the screen, the player loses one life.

* The coin then respawns off-screen at a random vertical position.

* The sound effect `miss_sound.play()` gives feedback for the miss.

🧠 **Teaching tip:**  
 This introduces **object recycling** — instead of destroying and creating new objects, we reposition them for performance and simplicity.

---

#### **4\. Collision Detection**

We check if the player collides with the coin using rectangle collision:

`if player_rect.colliderect(coin_rect):`  
    `score += 1`  
    `coin_sound.play()`

    `# Increase coin speed gradually`  
    `coin_velocity += COIN_ACCELERATION`

    `# Reposition the coin`  
    `coin_rect.x = WINDOW_WIDTH + BUFFER_DISTANCE`  
    `coin_rect.y = random.randint(64, WINDOW_HEIGHT - 32)`

* `colliderect()` is a built-in Pygame method for detecting rectangle overlaps.

* The coin’s speed increases over time, adding difficulty.

* Fractional velocity increases (like `+0.5`) have no visible effect until they reach the next integer.

🧠 **Teaching tip:**  
 Demonstrate how increasing the coin speed adds challenge. Let participants tweak the acceleration value (e.g., `1`, `0.25`, `0.1`) to visualize the impact.

---

#### **5\. Updating the HUD (Score & Lives)**

After collisions or misses, the HUD must display the new score and lives.  
 Because rendered text is static, we must re-render it every frame update.

`score_text = font.render("Score: " + str(score), True, GREEN, DARK_GREEN)`  
`lives_text = font.render("Lives: " + str(player_lives), True, GREEN, DARK_GREEN)`

* These new surfaces replace the old text each loop iteration.

* Only the text content changes; the rect positions stay the same.

🧠 **Teaching tip:**  
 Highlight why we **don’t re-render static text** like titles — saves processing time.

---

### **🎙️ Teaching Tips**

* **Explain visually:** Move the dragon beyond the boundary to show how movement restrictions work.

* **Debug live:** Temporarily print values of `player_rect.y` or `coin_rect.x` to show how positions update.

* **Engagement idea:** Ask students to make the coin fall from the top instead of moving sideways—simple modification, great learning.

* **Encourage testing:** Let them temporarily set `COIN_ACCELERATION = 5` to see rapid speed growth.

---

### **💡 Optional Pop Quiz Questions**

1. What’s the difference between `pygame.key.get_pressed()` and `pygame.KEYDOWN`?

2. Why must we re-render text when updating the HUD?

3. What happens when the coin’s X position becomes less than 0?

4. How does increasing the coin velocity each time affect gameplay difficulty?

5. Why can’t fractional velocity values (like 5.5 pixels) move smoothly in Pygame?

## **🕹️ Section 4: Game Over Logic & Restart Functionality**

### **🧭 Concept Overview**

This final section teaches students how to:

1. Detect when the player has **lost all lives**.

2. Display **game over** and **continue** messages.

3. **Pause the game loop** until the player presses a key or quits.

4. **Reset game variables** to restart the game.

5. Stop and replay background music appropriately.

By the end of this section, the game becomes a fully playable loop—from start to finish—reinforcing core concepts of game state management.

---

### **💻 Code Walkthrough**

#### **1\. Detecting Game Over**

After updating the HUD, check if the player has no remaining lives.

`# Check for game over`  
`if player_lives == 0:`  
    `# Display 'Game Over' and 'Continue' text`  
    `display_surface.blit(game_over_text, game_over_rect)`  
    `display_surface.blit(continue_text, continue_rect)`  
    `pygame.display.update()`

* When `player_lives` reaches zero, we display the **Game Over** and **Press Any Key to Play Again** messages.

* However, if we simply blit the text and continue the loop, it flickers and disappears.

* To prevent that, we’ll **pause the main game loop**.

🧠 **Teaching tip:**  
 Show the flicker bug live so students understand why pausing the loop is necessary.

---

#### **2\. Pausing the Game**

We need to **halt** the main loop while waiting for user input.

`pygame.mixer.music.stop()  # Stop background music`

`is_paused = True`  
`while is_paused:`  
    `for event in pygame.event.get():`  
        `# Check for quit or key press`  
        `if event.type == pygame.KEYDOWN:`  
            `# Reset the game`  
            `score = 0`  
            `player_lives = PLAYER_STARTING_LIVES`  
            `player_rect.y = WINDOW_HEIGHT // 2`  
            `coin_velocity = COIN_STARTING_VELOCITY`

            `pygame.mixer.music.play(-1, 0.0)  # Restart music`  
            `is_paused = False  # Resume game loop`

        `elif event.type == pygame.QUIT:`  
            `is_paused = False`  
            `running = False`

**What’s happening here:**

* The program stops all game logic but still processes events.

* Pressing **any key** resets the game state.

* Clicking the **X** quits the game entirely.

* Using a nested loop (`while is_paused`) gives fine control over paused behavior.

🧠 **Teaching tip:**  
 Explain that pausing doesn’t stop Pygame’s event queue — events still need to be handled to prevent the window from freezing.

---

#### **3\. Resetting the Game State**

When restarting, several variables need to be reset:

* `score` → back to `0`

* `player_lives` → reset to starting value

* `player_rect.y` → center of the screen

* `coin_velocity` → reset to starting speed

* Background music → restarted

`score = 0`  
`player_lives = PLAYER_STARTING_LIVES`  
`player_rect.y = WINDOW_HEIGHT // 2`  
`coin_velocity = COIN_STARTING_VELOCITY`  
`pygame.mixer.music.play(-1, 0.0)`

🧠 **Teaching tip:**  
 Highlight the benefit of using **constant variables** (`PLAYER_STARTING_LIVES`, `COIN_STARTING_VELOCITY`), which make tweaking gameplay simple.

---

#### **4\. Testing the Restart Logic**

The instructor demonstrates by:

1. Temporarily setting `PLAYER_STARTING_LIVES = 1` for quick testing.

2. Running the game and letting the player lose.

3. Pressing any key to verify the game resets properly.

4. Ensuring the quit button closes the program cleanly.

Common mistake:

`lives = PLAYER_STARTING_LIVES  # ❌ creates a new variable`  
`player_lives = PLAYER_STARTING_LIVES  # ✅ correctly resets`

This demonstrates **variable scope and naming discipline**.

---

#### **5\. Final Tuning**

To make the game faster or more exciting:

`PLAYER_VELOCITY = 10`  
`COIN_STARTING_VELOCITY = 10`  
`COIN_ACCELERATION = 0.5`

Because these values are constants defined at the top, changing them once updates all references in the code.

🧠 **Teaching tip:**  
 Encourage students to experiment with these constants — it helps them understand balancing and game design iteration.

---

### **🧩 Summary of Gameplay Flow**

| Stage | Action |
| ----- | ----- |
| Start | Music plays, game loop begins |
| During play | Player moves, coins move, collisions detected |
| On miss | Lose life, reposition coin |
| On collect | Gain point, increase coin speed |
| On zero lives | Display Game Over text, pause loop |
| On key press | Reset variables, restart music, resume |
| On quit | Exit loops and close game |

This flow completes the **gameplay loop cycle** — start, play, lose, restart, repeat.

---

### **🎙️ Teaching Tips**

* **Demonstrate errors intentionally** (e.g., forgetting to pause or misnaming `player_lives`) so students see debugging in action.

* **Explain nested loops** conceptually (main loop \+ pause loop) — use a simple “waiting room” analogy.

* **Discuss UX:** Why display “Press any key to continue”? Why stop music on game over? These are design choices as much as coding ones.

---

### **💡 Optional Pop Quiz Questions**

1. Why does the “Game Over” text disappear without pausing the loop?

2. What’s the difference between the `running` and `is_paused` flags?

3. Why is it good practice to use constant variables for values like `PLAYER_STARTING_LIVES`?

4. Which two events does the pause loop listen for?

5. What would happen if we forgot to call `pygame.mixer.music.stop()` when pausing?

