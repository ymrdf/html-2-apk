"Create a fully functional 2D Mobile Football Game using HTML5, CSS, and JavaScript with the following technical specifications:
1. Gameplay Mechanics:
Match Goal: The game must be a 'First to 5 Goals' match. The game ends only when a player or the CPU reaches exactly 5 goals.
Player Control: A 'Silver' colored circular player controlled by touch (drag) with full field access (no midline restriction).
CPU AI: A 'Gold' colored circular opponent that follows the ball's X-axis movement.
Physics: Realistic ball-player collision. The ball must bounce off the boundary walls and never go out of the field.
Post-Goal Reset: After a goal is scored, display a 'GOAL!' or 'LOST!' alert and pause the game for exactly 3 seconds before restarting the round. 
2. User Interface (Lobby & HUD):
Lobby Design: A professional dark-green gradient background.
Top Bar: Display 'Coins' (🟡) and 'Diamonds' (💎) side-by-side on the top-left, and a 'SHOP' button on the top-right.
Gift System: A 'Gift Box' (🎁) icon at the bottom-right. When clicked, it grants 50 coins. Implement a 24-hour countdown timer (HH:MM:SS) that appears after claiming, preventing another claim until the time is up.
Scoreboard: A large digital score display at the top center (e.g., 'CPU 0 / YOU 0'). 
3. Sound System (Web Audio API):
Kick Sound: A short 'pop' sound when the player/CPU hits the ball.
Wall Bounce: A subtle 'tick' sound when the ball hits boundaries.
Goal Sound: A celebratory melody when a goal is scored.
Match End: A 'Victory Tune' for winning (5 goals) and a 'Defeat Tune' for losing. 
4. Storage & Persistence:
Use localStorage to save the player's total Coins and the Gift Box timestamp so data is not lost when the browser is refreshed. 
5. Visual Styling:
Field: Dark green background with white boundary lines and a midline.
Goalposts: Clear white rectangular goal areas on the top and bottom edges.
Responsive: The canvas must fill the entire mobile screen."
