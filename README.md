# Classic Pong Game

A lightweight, single-file implementation of the classic arcade game Pong, built using HTML5 Canvas, CSS, and vanilla JavaScript. Play against a computer-controlled AI opponent right in your web browser with zero external dependencies.

# Features

Single-File Architecture: All HTML, CSS, and JavaScript are self-contained in one file for effortless setup and sharing.

Dual Controls: Seamlessly switch between mouse movement and keyboard arrow keys to control your paddle.

AI Opponent: Features a responsive computer-controlled paddle that tracks the ball's vertical movement.

Live Scoreboard: Tracks and displays both the player's and AI's scores directly on the canvas.

Randomized Ball Reset: Automatically resets the ball to the center with a randomized launch direction after every point scored.

# Getting Started

Because this game has no external dependencies or build steps, you can run it immediately:

Save the code as index.html (or any .html filename you prefer).

Double-click the file to open it in any modern web browser (Chrome, Firefox, Safari, Edge, etc.).

Start playing!

# Controls

You control the left paddle:

Mouse: Move your cursor up and down over the game canvas to position the paddle.

Keyboard: Press the Up Arrow (↑) and Down Arrow (↓) keys to move the paddle up and down.

# Customization

You can easily tweak the game's behavior by modifying a few variables inside the <script> tag:

AI Difficulty: Adjust the tracking multiplier in the update() function (0.1 by default). Higher values make the AI faster and harder to beat; lower values make it easier.

Ball Speed: Change the velocityX and velocityY values in the ball object and resetBall() function (default is 5).

Paddle Size: Modify paddleWidth (default 10) and paddleHeight (default 100).

Canvas Dimensions: Update the width and height attributes on the <canvas id="pong"> element.

# Technologies Used

HTML5 (<canvas> element)

CSS3 (Flexbox centering and minimal styling)

JavaScript (ES6) (requestAnimationFrame game loop, collision detection, and event listeners)
