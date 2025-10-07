# Teacher Notes: Game Dev for a day Tutorial

# **🎮 Lesson 1 \- Displaying a Surface**

## **1\. Concept Overview**

* In Pygame, the **display surface** is the game’s main window — everything in the game (backgrounds, sprites, text, etc.) is drawn onto it.

* The display surface is just one type of **surface**. Surfaces in Pygame can represent any image or area we can draw on.

* To keep the game window active, we need a **game loop**:

  * Runs continuously while the game is active.

  * Handles events (keyboard, mouse, quit).

  * Updates the game state.

  * Draws everything to the screen.

**Core takeaway:** Without a loop and event handling, the window will either close immediately or freeze (because it’s stuck in an infinite loop).

## **2\. Code Walkthrough**

### **Import and Initialize**

`import pygame`

`# Initialize all pygame modules`

`pygame.init()`

* `pygame.init()` initializes all imported modules (sound, graphics, input, etc.).

* Best practice: quit with `pygame.quit()` at the end to properly clean up.

### **Create Display Surface**

`WINDOW_WIDTH = 600`

`WINDOW_HEIGHT = 300`

`display_surface = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))`

`pygame.display.set_caption("Hello World!")`

* `set_mode((width, height))` → creates the main window (the display surface).

* Using **constants** (`WINDOW_WIDTH`, `WINDOW_HEIGHT`) makes tweaking easier.

* `set_caption("Hello World!")` → gives the window a title bar label.

---

### **Game Loop**

`running = True`

`while running:`

    `for event in pygame.event.get():`

        `print(event)`

        `if event.type == pygame.QUIT:`

            `running = False`

* `pygame.event.get()` retrieves a list of all events since the last loop iteration.

* **Events include:**

  * Mouse motion

  * Mouse button clicks

  * Key presses (down/up)

  * Window enter/leave

  * Quit (when user clicks the "X" to close window)

* `if event.type == pygame.QUIT:` → clean exit when user clicks the window close button.

---

### **End Game**

`pygame.quit()`

* Shuts down all initialized Pygame modules.

* Always a good practice for clean exit.

---

## **3\. Teaching Tips**

* Emphasize that **every Pygame program must have a game loop** — without it, the window closes immediately.

* Highlight the difference between:

  * **Initializing Pygame** (`pygame.init()` / `pygame.quit()`)

  * **Creating the display surface** (where all drawing happens).

* Point out the **importance of constants** for readability and easier adjustments.

* When showing `print(event)`, encourage participants to **move their mouse and press keys** to see the variety of events. This helps them understand how interactive input is captured.

* Warn about the "Not Responding" issue: this happens if you have a loop without handling events.

---

## **4\. Optional Pop Quiz Questions**

* **Q1:** What is the purpose of `pygame.init()`?  
   *(Answer: Initializes all imported Pygame modules, preparing them for use.)*

* **Q2:** What is a surface in Pygame?  
   *(Answer: An object that represents an image or drawable area; the display surface is the main window surface.)*

* **Q3:** Why do we need a game loop?  
   *(Answer: To keep the window open, process events, and update/draw the game continuously.)*

* **Q4:** Which event type is triggered when the user clicks the close button (X) on the window?  
   *(Answer: `pygame.QUIT`)*

# **🎮 Lesson 2: Drawing on a Display Surface**

## **1\. Concept Overview**

* Now that we know how to **create a display surface**, the next step is **drawing on it**.

* Pygame provides built-in methods to draw **basic geometric shapes**: lines, circles, and rectangles.

* To make these shapes visible, we must:

  1. Define **colors** (as RGB tuples).

  2. Use Pygame’s **draw functions** on the display surface.

  3. Call `pygame.display.update()` inside the game loop to refresh the screen.

💡 *Key concept*: In Pygame, the **origin (0,0)** is the **top-left corner** of the window.

* **X increases →** moving right.

* **Y increases ↓** moving down.

---

## **2\. Code Walkthrough**

### **a) Setting Up**

`import pygame`

`# Initialize Pygame`

`pygame.init()`

`# Create a display surface`

`WINDOW_WIDTH = 600`

`WINDOW_HEIGHT = 600`

`display_surface = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))`

`pygame.display.set_caption("Drawing Objects")`

➡️ This gives us a **600x600 window** titled *Drawing Objects*.

---

### **b) Defining Colors (RGB Tuples)**

`BLACK   = (0, 0, 0)`

`WHITE   = (255, 255, 255)`

`RED     = (255, 0, 0)`

`GREEN   = (0, 255, 0)`

`BLUE    = (0, 0, 255)`

`YELLOW  = (255, 255, 0)`

`CYAN    = (0, 255, 255)`

`MAGENTA = (255, 0, 255)`

* Each color is defined by three values (**R, G, B**), each ranging **0–255**.

* Examples:

  * `(0,0,0)` → black (no color)

  * `(255,255,255)` → white (all colors full)

  * `(255,0,0)` → red

---

### **c) Fill the Background**

`display_surface.fill(BLUE)`

➡️ Fills the entire screen with blue.

But note: Changes won’t show up until we **update the display**.

---

### **d) Drawing Shapes**

#### **Lines**

`pygame.draw.line(display_surface, RED,   (0,0),     (100,100), 5)  # red diagonal`

`pygame.draw.line(display_surface, GREEN, (100,100), (200,300), 1)  # thinner green line`

* Parameters: `(surface, color, start_pos, end_pos, thickness)`

#### **Circles**

`pygame.draw.circle(display_surface, WHITE,  (WINDOW_WIDTH//2, WINDOW_HEIGHT//2), 200, 6)  # outline`

`pygame.draw.circle(display_surface, YELLOW, (WINDOW_WIDTH//2, WINDOW_HEIGHT//2), 195, 0)  # filled`

* Parameters: `(surface, color, center, radius, thickness)`

* Use `0` for thickness to create a **filled circle**.

#### **Rectangles**

`pygame.draw.rect(display_surface, CYAN,    (500, 0,   100, 100))  # square`

`pygame.draw.rect(display_surface, MAGENTA, (500, 100,  50, 100))  # vertical rectangle`

* Parameters: `(surface, color, (x, y, width, height))`

* `(x,y)` \= top-left corner.

---

### **e) Game Loop & Updating Display**

`running = True`

`while running:`

    `for event in pygame.event.get():`

        `if event.type == pygame.QUIT:`

            `running = False`

    `# Update the display to show new drawings`

    `pygame.display.update()`

`pygame.quit()`

* The **game loop** keeps the window active.

* `pygame.display.update()` redraws everything each frame.

---

## **3\. Teaching Tips**

* Emphasize that **drawing happens once**, but the **update must run continuously** inside the loop.

* Clarify the **coordinate system**:

  * `(0,0)` is **top-left**, not bottom-left.

  * Moving **down increases Y**, which may confuse people coming from math/graph backgrounds.

* Point out that `pygame.display.flip()` and `pygame.display.update()` both refresh the screen, but `update()` allows **partial updates**.

* Encourage using **constants (ALL CAPS)** for colors and window dimensions to make code easier to tweak later.

---

## **4\. Optional Pop Quiz Questions**

1. In Pygame, what does the coordinate `(0,0)` represent?

2. What does the tuple `(255, 255, 0)` represent?

3. What’s the difference between setting `thickness=0` vs `thickness=6` in a circle?

4. If you want a rectangle starting at `(50,50)` with width `200` and height `100`, what tuple would you pass?

# **🎮 Lesson 3: Blitting Images**

## **1\. Concept Overview**

* So far, we’ve drawn **basic shapes** in Pygame, but games usually need **real images** (sprites, characters, backgrounds, etc.).

* In Pygame, loading and displaying an image involves **3 key steps**:

  1. **Load the image** → creates a new **surface** object.

  2. **Get the rect (rectangle)** → gives a bounding box around the surface, which we can use to position the image.

  3. **Blit (copy) the image** → draws (copies) the image surface onto the display surface at the rect’s coordinates.

💡 **“Blitting” \= Block Image Transfer** (copying pixels from one surface to another).  
 💡 **Rects (pygame.Rect objects)** are powerful: they not only hold size and position but also provide helpful attributes like `.topleft`, `.topright`, `.center`, etc.

---

## **2\. Code Walkthrough**

### **a) Setup**

`import pygame`

`# Initialize pygame`

`pygame.init()`

`# Create a display surface`

`WINDOW_WIDTH = 600`

`WINDOW_HEIGHT = 300`

`display_surface = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))`

`pygame.display.set_caption("Blitting Images!")`

➡️ Standard initialization \+ window setup.

---

### **b) Load Images as Surfaces**

`dragon_left_image = pygame.image.load("dragon_left.png")`

`dragon_left_rect = dragon_left_image.get_rect()`

`dragon_left_rect.topleft = (0, 0)`

`dragon_right_image = pygame.image.load("dragon_right.png")`

`dragon_right_rect = dragon_right_image.get_rect()`

`dragon_right_rect.topright = (WINDOW_WIDTH, 0)`

* `pygame.image.load()` → loads an image file as a **surface**.

* `.get_rect()` → creates a **Rect** object the same size as the image.

* Rect attributes allow easy positioning:

  * `.topleft`, `.topright`, `.bottomleft`, `.bottomright`, `.center`, etc.

---

### **c) Game Loop with Blitting**

`running = True`

`while running:`

    `for event in pygame.event.get():`

        `if event.type == pygame.QUIT:`

            `running = False`

    `# Copy images onto the display surface`

    `display_surface.blit(dragon_left_image, dragon_left_rect)`

    `display_surface.blit(dragon_right_image, dragon_right_rect)`

    `# Add a dividing line`

    `pygame.draw.line(display_surface, (255, 255, 255), (0, 75), (WINDOW_WIDTH, 75), 4)`

    `# Update display`

    `pygame.display.update()`

`pygame.quit()`

* `display_surface.blit(surface, rect)` → copies the surface (`dragon_left_image`) onto the display at the rect’s coordinates.

* Multiple images can be blitted in sequence — order matters (later blits draw over earlier ones).

* `pygame.display.update()` → refreshes the screen each frame.

---

## **3\. Teaching Tips**

* Emphasize that images are just **special surfaces**, and **Rects handle their position/size**.

* Stress the **3-step process**: Load → Rect → Blit.

* Show students that if they skip `blit()`, the image won’t appear, even if loaded correctly.

* Common pitfalls to point out:

  * Forgetting `pygame.display.update()` → images won’t show.

  * Image file not in the same directory → `pygame.error: Couldn't open …`.

* Link this to **HUD (Heads-Up Display)** design: the line under the dragons is a nice example of layering graphics.

---

## **4\. Optional Pop Quiz Questions**

1. What does “blitting” mean in Pygame?  
    *(Answer: Copying one surface onto another, usually onto the display surface.)*

2. Why do we call `.get_rect()` on an image surface?  
    *(Answer: To create a rectangle that defines the position and size of the image, making it easier to place on screen.)*

3. What’s the difference between `dragon_left_image` and `dragon_left_rect`?  
    *(Answer: The image is the surface data (pixels), the rect is the positioning information.)*

4. If we set `dragon_left_rect.center = (300, 150)`, where would the dragon be positioned?  
    *(Answer: In the exact center of the 600x300 window.)*

# **🎮*Lesson 3 – Blitting Text***

### ***1\. Concept Overview***

*In this lesson, you introduce participants to **displaying text in Pygame**. Text is important in games for showing scores, lives, messages, or instructions.*

*Key idea: **Displaying text in Pygame is almost identical to displaying images.***

* *With images, you load an image → get its rect → blit it to the screen.*

* *With text, you render the text onto a surface → get its rect → blit it to the screen.*

---

### ***2\. Code Walkthrough***

#### ***Step 1: Import and initialize Pygame***

*`import pygame`*

*`pygame.init()`*

*Every program starts by importing and initializing Pygame.*

#### ***Step 2: Create display surface***

*`WINDOW_WIDTH = 600`*

*`WINDOW_HEIGHT = 300`*

*`display_surface = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))`*

*`pygame.display.set_caption("Blitting Images!")`*

* *The display surface is where everything gets drawn.*

* *The caption is just the window’s title bar text.*

#### ***Step 3: Define colors***

*`GREEN = (0, 255, 0)`*

*`DARKGREEN = (10, 50, 10)`*

*`BLACK = (0, 0, 0)`*

* *Colors in Pygame are RGB tuples.*

* *Green will be used for text, dark green for the background, and black as a fallback.*

#### ***Step 4: See available fonts***

*`fonts = pygame.font.get_fonts()`*

*`for font in fonts:`*

    *`print(font)`*

* *`pygame.font.get_fonts()` lists all fonts available on the system.*

* *Useful for exploring what’s built into a participant’s machine.*

#### ***Step 5: Define fonts***

*`system_font = pygame.font.SysFont('calibri', 64)`*

*`custom_font = pygame.font.Font('AttackGraffiti.ttf', 32)`*

* *`SysFont` uses a system-installed font by name.*

* *`Font` loads a custom font file (must be in the same directory).*

* *Sizes are in pixels.*

#### ***Step 6: Render text***

*`system_text = system_font.render("Dragons Rule!", True, GREEN, DARKGREEN)`*

*`custom_text = custom_font.render("Move the dragon soon!", True, GREEN)`*

* *`.render()` turns a string into a **Surface**.*

* *Parameters:*

  1. *Text string*

  2. *Antialiasing (`True` \= smoother text)*

  3. *Text color*

  4. *Background color (optional – if omitted, it’s transparent)*

#### ***Step 7: Get rects and position text***

*`system_text_rect = system_text.get_rect()`*

*`system_text_rect.center = (WINDOW_WIDTH//2, WINDOW_HEIGHT//2)`*

*`custom_text_rect = custom_text.get_rect()`*

*`custom_text_rect.center = (WINDOW_WIDTH//2, WINDOW_HEIGHT//2 + 100)`*

* *`.get_rect()` gives a rectangle that represents the size/position of the text surface.*

* *Positioning is done by modifying attributes like `.center`, `.x`, `.y`.*

* *Here, one text is centered, the other is slightly lower.*

#### ***Step 8: Game loop – blit text***

*`running = True`*

*`while running:`*

    *`for event in pygame.event.get():`*

        *`if event.type == pygame.QUIT:`*

            *`running = False`*

    *`# Draw text surfaces`*

    *`display_surface.blit(system_text, system_text_rect)`*

    *`display_surface.blit(custom_text, custom_text_rect)`*

    *`pygame.display.update()`*

*`pygame.quit()`*

* *Always blit (copy) the surface onto the display before updating.*

* *Update the display with `pygame.display.update()`.*

* *Closing the window ends the loop.*

---

### ***3\. Teaching Tips***

* ***Highlight similarity to blitting images.** This makes text feel less like a new concept and more like a variation.*

* *Emphasize the difference between **fonts** and **rendered text surfaces**. Fonts define the style, but nothing appears until `.render()` is called.*

* *Participants often forget to call `pygame.display.update()` — remind them that surfaces won’t show without it.*

* *If custom fonts don’t load, check that the `.ttf` file is in the **same folder** as the script.*

---

### ***4\. Optional Pop Quiz Questions***

1. *What’s the difference between `pygame.font.SysFont()` and `pygame.font.Font()`?*

2. *What happens if you don’t pass a background color to `.render()`?*

3. *After rendering text, why do we call `.get_rect()`?*

4. *What’s the role of `pygame.display.update()`?*

# **🎮 Lesson 5 – Adding Sounds**

### **1\. Concept Overview**

So far, students have seen how to create visuals (shapes, images, text). This lesson introduces **sound**, which is equally important for making a game feel immersive and engaging.

Pygame provides the **`mixer` module** to handle audio. There are two main kinds of audio:

1. **Sound effects** → short clips (jumps, explosions, hits).

2. **Background music** → longer looping tracks.

---

### **2\. Code Walkthrough**

#### **Step 1: Setup (same as always)**

`import pygame`

`pygame.init()`

`WINDOW_WIDTH = 600`

`WINDOW_HEIGHT = 300`

`display_surface = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))`

`pygame.display.set_caption("Adding Sounds!")`

* Import Pygame, initialize, and create a game window.

* Nothing new here — reinforce muscle memory.

---

#### **Step 2: Load sound effects**

`sound_1 = pygame.mixer.Sound('sound_1.wav')`

`sound_2 = pygame.mixer.Sound('sound_2.wav')`

* `pygame.mixer.Sound()` loads a sound file into memory.

* Files should be in the same directory as the script.

---

#### **Step 3: Play sound effects**

`sound_1.play()`

`pygame.time.delay(2000)  # wait 2 seconds`

`sound_2.play()`

`pygame.time.delay(2000)`

* `play()` starts the sound.

* Sounds can overlap, so `pygame.time.delay()` gives time for one to finish before another begins.

---

#### **Step 4: Adjust volume**

`sound_2.set_volume(0.1)`

`sound_2.play()`

* `set_volume()` takes a value between `0.0` (silent) and `1.0` (full volume).

* Once set, the new volume applies to all future plays of that sound.

---

#### **Step 5: Load background music**

`pygame.mixer.music.load('music.wav')`

* Background music is handled with `pygame.mixer.music` (different from `Sound`).

---

#### **Step 6: Play and stop background music**

`pygame.mixer.music.play(-1, 0.0)  # loop forever, start at 0.0 seconds`

`pygame.time.delay(1000)`

`sound_2.play()  # play effect over the music`

`pygame.time.delay(5000)`

`pygame.mixer.music.stop()`

* `play(loops, start_time)` →

  * `loops = -1` means loop forever.

  * `start_time = 0.0` means start at the beginning.

* `stop()` halts the music.

* Sound effects and music can play **together**.

---

#### **Step 7: Add game loop**

`running = True`

`while running:`

    `for event in pygame.event.get():`

        `if event.type == pygame.QUIT:`

            `running = False`

`pygame.quit()`

* Standard loop so the window stays open until closed.

---

### **3\. Teaching Tips**

* **Show the difference**: sound effects (`pygame.mixer.Sound`) vs. music (`pygame.mixer.music`).

* Point out that **sound effects are short and loaded in memory**, while **music streams in the background**.

* Remind students: files must be in the same folder as the script (otherwise, `FileNotFoundError`).

* Encourage experimenting: lower the volume, try different delays, or overlap sounds.

---

### **4\. Common Errors**

* **Forgetting `.wav` extension** → Pygame won’t find the file.

* **Custom formats** (like `.mp3`) → may not work depending on the system. Stick to `.wav` for now.

* **Not adding a delay** → multiple sounds might trigger so quickly that only the last one is heard.

---

### **5\. Optional Pop Quiz Questions**

1. What’s the difference between `pygame.mixer.Sound` and `pygame.mixer.music`?

2. What does `sound.set_volume(0.0)` do?

3. What arguments do we pass to `pygame.mixer.music.play()` to loop music forever?

4. Can you play a sound effect while background music is playing?

# **🎮 Lesson 6 – Discrete Keyboard Movement**

### **1\. Concept Overview**

* Up to now, we’ve displayed images, shapes, text, and even played sounds — but games aren’t really interactive without **movement**.

* This lesson introduces **discrete keyboard input**: the object moves **one step per key press**.

* Later, you’ll contrast this with **continuous movement** (holding a key to keep moving).

* Discrete movement is perfect for turn-based or grid-based games (think chess, puzzle games, or tile-based movement).

---

### **2\. Code Walkthrough**

#### **Step 1: Setup window and initialize**

`import pygame`

`pygame.init()`

`WINDOW_WIDTH = 600`

`WINDOW_HEIGHT = 300`

`display_surface = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))`

`pygame.display.set_caption("Discrete Movement!")`

* Standard setup: import, initialize, set window size and caption.

---

#### **Step 2: Define a constant for velocity**

`VELOCITY = 30`

* `VELOCITY` controls how far the object moves per key press.

* Defined once → easy to tweak gameplay later without changing multiple lines.

* Using constants makes your code more flexible and readable.

---

#### **Step 3: Load image and set starting position**

`dragon_image = pygame.image.load("dragon_right.png")`

`dragon_rect = dragon_image.get_rect()`

`dragon_rect.centerx = WINDOW_WIDTH // 2`

`dragon_rect.bottom = WINDOW_HEIGHT`

* Load image into a **Surface**.

* Use `.get_rect()` to wrap it in a **Rect** object (manages position & collisions).

* Center horizontally, place at bottom of screen.

---

#### **Step 4: Main game loop & quit handling**

`running = True`

`while running:`

    `for event in pygame.event.get():`

        `print(event)  # debugging tool`

        `if event.type == pygame.QUIT:`

            `running = False`

* Loop runs until player closes window.

* Printing events helps visualize what’s happening (e.g., seeing `KEYDOWN` events).

---

#### **Step 5: Handle discrete movement with KEYDOWN**

`if event.type == pygame.KEYDOWN:`

    `if event.key == pygame.K_LEFT:`

        `dragon_rect.x -= VELOCITY`

    `if event.key == pygame.K_RIGHT:`

        `dragon_rect.x += VELOCITY`

    `if event.key == pygame.K_UP:`

        `dragon_rect.y -= VELOCITY`

    `if event.key == pygame.K_DOWN:`

        `dragon_rect.y += VELOCITY`

* `KEYDOWN` event fires once each time a key is pressed.

* `event.key` tells you *which key*.

* Pygame provides symbolic constants like `pygame.K_LEFT`, `pygame.K_UP`.

* Movement is achieved by modifying the rect’s `x` and `y` coordinates.

---

#### **Step 6: Clear, draw, update**

`display_surface.fill((0, 0, 0))  # wipe screen (black background)`

`display_surface.blit(dragon_image, dragon_rect)  # draw dragon`

`pygame.display.update()  # refresh screen`

* Always **clear screen** before redrawing, or old frames “stack up.”

* `blit` draws the image at its rect’s position.

* `update` makes the new frame visible.

---

#### **Step 7: Quit**

`pygame.quit()`

* Properly ends the game.

---

### **3\. Teaching Tips**

* Reinforce the difference between **KEYDOWN** and **KEYUP**: KEYDOWN happens once when a key is pressed, KEYUP when it’s released.

* Point out why the screen is cleared each loop — otherwise you get the “trailing” effect of multiple dragons.

* Show how changing `VELOCITY` instantly changes movement speed (e.g., from `30` to `10`).

* Mention that Pygame’s coordinate system starts at **top-left** → `y` increases downward.

* Debug trick: `print(event)` helps see what’s happening under the hood.

---

### **4\. Common Errors**

* Forgetting to clear the display (`fill`) → object leaves trails.

* Typing numeric values directly instead of using `VELOCITY` → harder to maintain.

* Using `KEYDOWN` but expecting continuous movement when holding the key (that’s a later lesson).

---

### **5\. Optional Pop Quiz Questions**

1. What’s the difference between **discrete movement** and **continuous movement**?

2. Why do we need `display_surface.fill()` before drawing each frame?

3. If `dragon_rect.y -= VELOCITY`, does the dragon move **up** or **down**? Why?

4. What happens if you forget to call `pygame.display.update()`?

# **🎮 Lesson 7 – Mouse Movement**

### **1\. Concept Overview**

* So far, we’ve controlled movement with the **keyboard**.

* This lesson introduces **mouse events** in Pygame, which let us interact with the game using:

  * **Mouse clicks** (`MOUSEBUTTONDOWN`)

  * **Mouse motion** (`MOUSEMOTION`)

  * **Button states** (e.g., dragging with left click)

* Mouse input is often used for:

  * Point-and-click games (adventure, puzzle)

  * Aiming mechanics in shooters

  * Drag-and-drop UIs

---

### **2\. Code Walkthrough**

#### **Step 1: Setup**

`import pygame`

`pygame.init()`

`WINDOW_WIDTH = 600`

`WINDOW_HEIGHT = 300`

`display_surface = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))`

`pygame.display.set_caption("Mouse Movement!")`

* Same window setup as before.

---

#### **Step 2: Load image & initial position**

`dragon_image = pygame.image.load("dragon_right.png")`

`dragon_rect = dragon_image.get_rect()`

`dragon_rect.topleft = (25, 25)`

* Place dragon near the top-left corner (`.topleft`).

* Later we’ll move it based on **mouse position**.

---

#### **Step 3: Main loop & quit handling**

`running = True`

`while running:`

    `for event in pygame.event.get():`

        `if event.type == pygame.QUIT:`

            `running = False`

* Standard quit check.

---

#### **Step 4: Move dragon on mouse click**

`if event.type == pygame.MOUSEBUTTONDOWN:`

    `print(event)  # Debugging`

    `mouse_x = event.pos[0]`

    `mouse_y = event.pos[1]`

    `dragon_rect.centerx = mouse_x`

    `dragon_rect.centery = mouse_y`

* `MOUSEBUTTONDOWN` fires when a button is clicked.

* `event.pos` is a tuple `(x, y)` with click coordinates.

* `rect.centerx / rect.centery` centers the dragon on the click.

* If you used `.x` and `.y` instead, the **top-left corner** of the dragon would align with the click.

---

#### **Step 5: Dragging with mouse motion**

`if event.type == pygame.MOUSEMOTION and event.buttons[0] == 1:`

    `print(event)  # Debugging`

    `mouse_x = event.pos[0]`

    `mouse_y = event.pos[1]`

    `dragon_rect.centerx = mouse_x`

    `dragon_rect.centery = mouse_y`

* `MOUSEMOTION` fires whenever the mouse moves.

* `event.buttons` tells you which buttons are pressed while moving:

  * `(1, 0, 0)` → left button down

  * `(0, 1, 0)` → middle button down

  * `(0, 0, 1)` → right button down

* Here: only drag when **left button is pressed**.

---

#### **Step 6: Draw & update**

`display_surface.fill((0, 0, 0))  # Clear screen`

`display_surface.blit(dragon_image, dragon_rect)`

`pygame.display.update()`

* Wipes screen and redraws dragon at new position.

---

#### **Step 7: Quit**

`pygame.quit()`

---

### **3\. Teaching Tips**

* Use `print(event)` often to show students the **raw event data**. This builds intuition for what Pygame is tracking.

* Point out why we use `.center` instead of `.topleft` → better alignment with cursor.

* Show how `event.buttons` changes depending on which mouse button is held down.

* Contrast **click-to-move** (discrete placement) vs **click-and-drag** (continuous following).

---

### **4\. Common Errors**

* Forgetting to check `event.buttons` when dragging → dragon follows the mouse at all times (even without clicking).

* Mixing up tuple indices (`event.pos[0]` is **x**, `event.pos[1]` is **y**).

* Using `.x` and `.y` instead of `.centerx` and `.centery` → misaligned placement.

---

### **5\. Optional Pop Quiz Questions**

1. What’s the difference between `MOUSEBUTTONDOWN` and `MOUSEMOTION`?

2. Why do we use `event.pos` instead of hardcoding numbers?

3. If `event.buttons == (0, 0, 1)`, which mouse button is being pressed?

4. Why do we update `dragon_rect.center` instead of `dragon_rect.topleft`?

# **🎮 Lesson 8 – Continuous Keyboard Movement**

## **1\. Concept Overview**

* In the last lessons, we moved objects with **discrete key presses** (move once per press) or the **mouse**.

* Most games allow **continuous movement**: when you hold a key, the character keeps moving until you release it.

* This requires detecting **keys being held down**, not just pressed once.

* We also need to control game speed across all computers using a **clock** and **frames per second (FPS)**.

---

## **2\. Code Walkthrough**

### **Basic Setup**

`import pygame`

`pygame.init()`

`WINDOW_WIDTH = 600`

`WINDOW_HEIGHT = 300`

`display_surface = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))`

`pygame.display.set_caption("Continuous Movement!")`

* Standard Pygame setup: initialize, create display, set caption.

---

### **Clock and FPS**

`FPS = 60`

`clock = pygame.time.Clock()`

* **FPS (frames per second):** Controls how many times the game loop runs per second.

* **Clock object:** Keeps the loop consistent across different machines.

---

### **Game Values**

`VELOCITY = 5`

* The **speed** (in pixels per frame) at which the dragon moves.

---

### **Load Images and Position**

`dragon_image = pygame.image.load("dragon_right.png")`

`dragon_rect = dragon_image.get_rect()`

`dragon_rect.center = (WINDOW_WIDTH//2, WINDOW_HEIGHT//2)`

* Load dragon sprite.

* Place it in the center of the window.

---

### **Main Loop**

`running = True`

`while running:`

    `for event in pygame.event.get():`

        `if event.type == pygame.QUIT:`

            `running = False`

* Basic event handling (quit event).

---

### **Get Keys Held Down**

`keys = pygame.key.get_pressed()`

`print(keys)`

* `pygame.key.get_pressed()` returns a list of all keys:

  * `0` → not pressed

  * `1` → pressed

* Example: if the left arrow key is held, `keys[pygame.K_LEFT]` \== 1 (True).

---

### **Move the Dragon Continuously**

`if keys[pygame.K_LEFT]:`

    `dragon_rect.x -= VELOCITY`

`if keys[pygame.K_RIGHT]:`

    `dragon_rect.x += VELOCITY`

`if keys[pygame.K_UP]:`

    `dragon_rect.y -= VELOCITY`

`if keys[pygame.K_DOWN]:`

    `dragon_rect.y += VELOCITY`

* Adjusts the dragon’s rectangle based on velocity.

* Movement continues as long as the key is held.

---

### **Draw and Update**

`display_surface.fill((0, 0, 0))`

`display_surface.blit(dragon_image, dragon_rect)`

`pygame.display.update()`

* Clears screen, blits the dragon, updates display.

---

### **Tick the Clock**

`clock.tick(FPS)`

* Limits loop to **60 FPS**.

* Without this, movement would depend on CPU speed → inconsistent gameplay.

---

### **End the Game**

`pygame.quit()`

---

## **3\. Teaching Tips**

* Emphasize the **difference between key events and held keys**:

  * `KEYDOWN` / `KEYUP` are events (discrete).

  * `get_pressed()` checks continuous state.

* Without a clock, the dragon moves **too fast** because the loop runs as fast as the computer allows.

* Show FPS changes (e.g., 10 FPS vs. 120 FPS) so participants *see* the difference.

* Clarify that **VELOCITY \+ FPS \= movement speed**. Both affect how fast the sprite appears to move.

---

## **4\. Optional Pop Quiz Questions**

1. What’s the difference between `KEYDOWN` and `get_pressed()`?

2. Why do we need a clock when handling continuous movement?

3. If we increase FPS but keep velocity the same, what happens?

4. If we double velocity but keep FPS the same, what happens?

# **🎮 Lesson 9 – Movement Restrictions**

## **1\. Concept Overview**

* In the last lesson, the dragon could **move continuously** but still fly **off-screen**.

* In most games, player movement is **restricted to the game window** — you don’t want the character disappearing outside the boundaries.

* This lesson introduces **boundary checks** using the sprite’s rectangle (`rect`) to keep movement within the visible window.

* We’ll also expand controls: instead of only arrow keys, we’ll allow **WASD controls** (common in PC gaming).

---

## **2\. Code Walkthrough**

### **Setup Recap**

`WINDOW_WIDTH = 600`

`WINDOW_HEIGHT = 300`

`VELOCITY = 5`

* Standard window setup.

* Dragon sprite is centered initially.

---

### **Restricting Movement with `rect` Boundaries**

`if (keys[pygame.K_LEFT] or keys[pygame.K_a]) and dragon_rect.left > 0:`

    `dragon_rect.x -= VELOCITY`

* Move left if:

  1. Left arrow OR `A` is pressed.

  2. The dragon’s **left edge** is still inside the screen (`> 0`).

`if (keys[pygame.K_RIGHT] or keys[pygame.K_d]) and dragon_rect.right < WINDOW_WIDTH:`

    `dragon_rect.x += VELOCITY`

* Move right if:

  1. Right arrow OR `D` is pressed.

  2. The dragon’s **right edge** is less than the window width.

`if (keys[pygame.K_UP] or keys[pygame.K_w]) and dragon_rect.top > 0:`

    `dragon_rect.y -= VELOCITY`

* Move up if:

  1. Up arrow OR `W` is pressed.

  2. The dragon’s **top edge** is greater than `0`.

`if (keys[pygame.K_DOWN] or keys[pygame.K_s]) and dragon_rect.bottom < WINDOW_HEIGHT:`

    `dragon_rect.y += VELOCITY`

* Move down if:

  1. Down arrow OR `S` is pressed.

  2. The dragon’s **bottom edge** is less than window height.

---

### **Why This Works**

* `rect` objects in Pygame store **edges**: `.left`, `.right`, `.top`, `.bottom`.

* By comparing these edges to the window size, we ensure the dragon never leaves the visible area.

* Combining conditions with **AND** (`and`) means:

  * Player can only move in that direction if both the key is pressed **and** the sprite hasn’t reached the boundary.

---

### **Multiple Control Schemes**

* The code combines **OR conditions** for controls:

  * Left movement: Arrow key OR `A`.

  * Right movement: Arrow key OR `D`.

  * Up movement: Arrow key OR `W`.

  * Down movement: Arrow key OR `S`.

Example (move left):

`if (keys[pygame.K_LEFT] or keys[pygame.K_a]) and dragon_rect.left > 0:`

    `dragon_rect.x -= VELOCITY`

* Parentheses group the OR condition → ensures either key works, as long as the boundary condition is true.

---

## **3\. Teaching Tips**

* Emphasize the **logic order**:

  * Key pressed?

  * Inside boundary?

  * Only then → move.

* Demo the difference: run the game **without boundary checks**, show dragon disappearing → then add checks.

* Stress the usefulness of `rect` attributes (`.top`, `.bottom`, `.left`, `.right`) — students will use these constantly in games.

* Show off the **flexibility of controls**: why WASD is common in PC gaming.

---

## **4\. Optional Pop Quiz Questions**

1. What happens if we forget to check `dragon_rect.right < WINDOW_WIDTH`?

2. Why do we check `.left > 0` instead of `.x > 0`?

3. How does the OR condition allow multiple control schemes?

4. Can you think of a game where the player **should** be able to leave the screen?

# **🎮 Lesson 10 – Collision Detection**

## **1\. Concept Overview**

Collision detection is a **fundamental part of games**:

* Determines when two objects interact (e.g., player touching an enemy, player picking up a coin).

* Allows us to trigger events such as losing a life, scoring points, stopping movement, or changing direction.

* In Pygame, collisions are most commonly detected using **rectangles (rects)** that “wrap around” images.

Key idea:  
 👉 If two rects overlap, a collision is detected.

---

## **2\. Code Walkthrough**

### **Setup**

`import pygame, random`

`pygame.init()`

* Importing both `pygame` and `random` (needed to reposition the coin later).

### **Display**

`WINDOW_WIDTH = 600`

`WINDOW_HEIGHT = 300`

`display_surface = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))`

`pygame.display.set_caption("Collision Detection!")`

* Standard 600×300 window.

### **Game values**

`FPS = 60`

`clock = pygame.time.Clock()`

`VELOCITY = 5`

* Same clock-based frame rate control as earlier.

* `VELOCITY` sets dragon’s movement speed.

### **Load images**

`dragon_image = pygame.image.load("dragon_right.png")`

`dragon_rect = dragon_image.get_rect()`

`dragon_rect.topleft = (25, 25)`

`coin_image = pygame.image.load("coin.png")`

`coin_rect = coin_image.get_rect()`

`coin_rect.center = (WINDOW_WIDTH//2, WINDOW_HEIGHT//2)`

* Dragon starts near top-left corner.

* Coin starts in the center of the screen.

### **Movement with restrictions**

`if keys[pygame.K_LEFT] and dragon_rect.left > 0:`

    `dragon_rect.x -= VELOCITY`

* Same restriction logic from Lesson 9, preventing the dragon from leaving the window.

* Arrow keys move the dragon.

### **Collision Detection**

`if dragon_rect.colliderect(coin_rect):`

    `print("HIT")`

    `coin_rect.x = random.randint(0, WINDOW_WIDTH - 32)`

    `coin_rect.y = random.randint(0, WINDOW_HEIGHT - 32)`

* `colliderect()` checks if two rects overlap.

* On collision:

  * Print `"HIT"` in the console.

  * Move the coin to a random position within the screen.

  * Subtracting `32` ensures the coin’s full 32×32 image stays on-screen.

### **Drawing Rects (visual debugging)**

`pygame.draw.rect(display_surface, (0, 255, 0), dragon_rect, 1)`

`pygame.draw.rect(display_surface, (255, 255, 0), coin_rect, 1)`

* Thin outlines around the images show the rect boundaries.

* Useful for **understanding how collisions are calculated**.

---

## **3\. Teaching Tips**

* Emphasize that **rects are invisible “hitboxes”** around sprites — collisions happen when these boxes overlap, not pixel-by-pixel.

* Stress why we subtract the coin size (`32`) when repositioning: otherwise part of it could go off-screen.

* Demo how collisions work by running into the coin multiple times — the coin should always jump to a new position.

* Let participants see the `print("HIT")` in the console so they understand that code can trigger *any* response (score, sound effect, etc.).

⚠️ Common pitfalls to watch for:

* Forgetting to import `random`.

* Misusing `.x/.y` vs `.left/.top` — clarify that they all move the rect but represent different reference points.

* Forgetting to subtract the coin size → coin may disappear partly off-screen.

---

## **4\. Optional Pop Quiz Questions**

* **Q1:** What method do we call on a rect to check for collisions?

* **Q2:** Why do we subtract `32` when randomly placing the coin?

* **Q3:** Does it matter if we call `dragon_rect.colliderect(coin_rect)` or `coin_rect.colliderect(dragon_rect)`?

