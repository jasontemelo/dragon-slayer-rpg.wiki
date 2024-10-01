# Dragon Slayer RPG Technical Document

Dragon Slayer RPG is a text-based role-playing game where the player can go to different locations, purchase items, fight monsters, and collect resources like gold and experience points (XP). The main objective is to become strong enough to defeat the dragon to win the game. Dragon Slayer RPG is built using HTML, CSS, and JavaScript. I created this game as part of FreeCodeCamp’s JavaScript Course, based on their Dragon Repeller certification project.
Link to live version of game (Netlify): https://rpg-dragon-slayer.netlify.app/


## # HTML Structure
The HTML file defines the structure of the game, including the game area, stats, controls, and various sections to display information dynamically.

`<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <link rel="stylesheet" href="./styles.css" />
    <title>Dragon Slayer RPG</title>
  </head>
  <body>
    <div id="game">
      <div id="stats">
        <span class="stat"
          >XP: <strong><span id="xpText">0</span></strong></span
        >
        <span class="stat"
          >Health: <strong><span id="healthText">100</span></strong></span
        >
        <span class="stat"
          >Gold: <strong><span id="goldText">50</span></strong></span
        >
      </div>
      <div id="controls">
        <button id="button1">Go to shop</button>
        <button id="button2">Go to cave</button>
        <button id="button3">Fight dragon</button>
      </div>
      <div id="monsterStats">
        <span class="stat"
          >Monster Name: <strong><span id="monsterName"></span></strong
        ></span>
        <span class="stat"
          >Health: <strong><span id="monsterHealth"></span></strong
        ></span>
      </div>
      <div id="text">
        Welcome to Dragon Slayer. You must defeat the dragon that is preventing
        people from leaving the town. You are in the town square. Where do you
        want to go? Use the buttons above.
      </div>
    </div>
    <script src="./script.js"></script>
  </body>
</html>
`

### Elements
* Game Container (#game): Main container for the game.
* Stats (#stats): Displays the player's XP, health, and gold.
* Controls (#controls): Buttons for navigating different actions/locations.
* Monster Stats (#monsterStats): Displays the monster's name and health when fighting.
* Text Display (#text): Shows the game narrative and updates based on player actions.

## CSS Styling
The CSS file (styles.css) defines the visual appearance of the game, including colors, fonts, and layout.

![css-styling](https://github.com/user-attachments/assets/014599f4-044c-47d2-a47e-91fcd22a4658)

Styling Highlights
* Body: Dark background color to create a contrasting game area.
* Game Container (#game): Centered container with white background.
* Controls and Stats: Bordered sections to visually separate them from the game narrative (textbox).
* Buttons: Styled with a gradient background and border to make them visually appealing and interactive.

## JavaScript Functionality

The JavaScript file (script.js) contains the game logic, including event handlers for buttons, game state management, and updates to the game display.

### Game Variables
The let keyword is used to assign the variables in Dragon Slayer RPG because the values are dynamically reassigned as the game goes on.

![js-game-variables](https://github.com/user-attachments/assets/665e035b-3bb5-49c9-9f88-963753c727f2)

### Element Selectors

![js-element-selectors](https://github.com/user-attachments/assets/ab36ca41-7a77-431e-96bf-9c96cf9f8161)

## Game Data

### Weapons

![js-weapons](https://github.com/user-attachments/assets/ef29e11b-f2b8-4d5d-b096-ca7d9bfc40fe)

### Monsters

![js-monsters](https://github.com/user-attachments/assets/9830b8b6-43c8-4605-aa00-1839eff6f247)


### Locations
Arrays that contain elements specific for each location.

![js-locations-1-2-3-4](https://github.com/user-attachments/assets/4699b49a-36fb-4a17-84b6-38a29178d36c)

![js-locations-5-6-7-8](https://github.com/user-attachments/assets/2452ca97-a05d-4203-9215-7f49172d6ad7)

### Functions

### Navigation and Updates
Function for navigating between locations (town square, shop, cave, dragon).

![js-update-location](https://github.com/user-attachments/assets/96e3730c-9fa3-45d5-ac70-20a13e049087)

### Shop Functions
Functions for buying health in the shop.

![js-buy-health](https://github.com/user-attachments/assets/7af7fe14-c045-4b19-b4af-41edc19c9a65)

Function for buying weapons in the shop.

![js-buy-weapon](https://github.com/user-attachments/assets/c18b6db3-af67-4fc1-bca6-33608b5d2c52)

Function for selling weapons in the shop; available only if player has bought the most powerful weapon.

![js-sell-weapon](https://github.com/user-attachments/assets/26c88fcc-8e6c-4c6f-8c0c-f277db136ad9)

### Combat Functions
Function for initializing combat sequences with monsters.

![js-fight-functions](https://github.com/user-attachments/assets/59f5720e-810c-4331-9e95-ea7574402abe)

Functions for calculating if player attack hits monster and the amount of damage dealt based on currently equipped weapon.

![js-attack-functions](https://github.com/user-attachments/assets/0eb469d9-04e6-4cd0-91e2-d86cb8cc7dfa)

Function for calculating monster’s attack damage based on their level.

![js-monster-attack-value](https://github.com/user-attachments/assets/4d5ec89d-588b-44fe-968e-1a7a721fdd95)


Function for determining if monster is hit and damaged by player attack.

![js-monster-hit](https://github.com/user-attachments/assets/908c0679-e6c8-41b9-8e2a-9781dafd5203)

Function for evading a monster attack when choosing the “Dodge” button.

![js-dodge](https://github.com/user-attachments/assets/a3257d19-fb53-477c-8093-899df26bf297)

Function for calculating gold and XP rewards from defeating a monster.

![js-defeat-monster](https://github.com/user-attachments/assets/7fd28a90-df92-459f-b90a-2c87ea857796)

Functions that updated player location when winning or losing a fight.

![js-lose-function](https://github.com/user-attachments/assets/72958bdc-64af-4676-87b1-510d4cb25a96)

If the player reaches zero Health, the game ends with a “You die” text message and the only buttons available are bound to the restart function.

![js-win-function](https://github.com/user-attachments/assets/7c253c68-25bc-4efd-8392-86b76ce12f1d)

If the player defeats the dragon, the game ends with the message "You defeat the dragon! YOU WIN THE GAME”. All the buttons available will then be bound to the restart function.

### Utility Functions
Function for resetting the game to their default values.

![js-restart-function](https://github.com/user-attachments/assets/13d3828c-61bc-415d-bda3-64f83aa284ae)

Functions for initializing the secret (easter egg) event where the player can either win gold or lose health.

The easter egg activates when you select one of the three “Return to town” buttons after defeating a monster. You will get to choose between two numbers, each one giving you either (a) 20 gold or (b) -10 health points. If you have exactly 10 health and receive the 10 damage from the easter egg, death condition applies and you lose. Otherwise, the game continues as usual.

![js-easter-egg-function](https://github.com/user-attachments/assets/82949d03-acb9-4121-88e7-83b6ea2837aa)
