# Dragon Slayer RPG Technical Document

Dragon Slayer RPG is a text-based role-playing game where the player can go to different locations, purchase items, fight monsters, and collect resources like gold and experience points (XP). The main objective is to become strong enough to defeat the dragon to win the game. Dragon Slayer RPG is built using HTML, CSS, and JavaScript. I created this game as part of FreeCodeCamp’s JavaScript Course, based on their Dragon Repeller certification project.
Link to live version of game (Netlify): https://rpg-dragon-slayer.netlify.app/


## # HTML Structure
The HTML file defines the structure of the game, including the game area, stats, controls, and various sections to display information dynamically.
Structure
<!DOCTYPE html>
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

### Elements
* • Game Container (#game): Main container for the game.
* • Stats (#stats): Displays the player's XP, health, and gold.
* • Controls (#controls): Buttons for navigating different actions/locations.
* • Monster Stats (#monsterStats): Displays the monster's name and health when fighting.
* • Text Display (#text): Shows the game narrative and updates based on player actions.

## CSS Styling
The CSS file (styles.css) defines the visual appearance of the game, including colors, fonts, and layout.

* {
  font-family: arial;
  font-size: 15px;
}

body {
  background-color: #0a0a23;
}

#text {
  background-color: #0a0a23;
  color: #ffffff;
  padding: 10px;
}

#game {
  max-width: 500px;
  max-height: 400px;
  background-color: #ffffff;
  color: #ffffff;
  margin: 30px auto 0px;
  padding: 10px;
}

#controls,
#stats {
  border: 1px solid #0a0a23;
  padding: 5px;
  color: #0a0a23;
}

#monsterStats {
  display: none;
  border: 1px solid #0a0a23;
  padding: 5px;
  color: #ffffff;
  background-color: #c70d0d;
}

.stat {
  padding-right: 10px;
}

button {
  cursor: pointer;
  color: #0a0a23;
  background-color: #feac32;
  background-image: linear-gradient(#fecc4c, #ffac33);
  border: 3px solid #feac32;
}
Styling Highlights
* • Body: Dark background color to create a contrasting game area.
* • Game Container (#game): Centered container with white background.
* • Controls and Stats: Bordered sections to visually separate them from the game narrative.
* • Buttons: Styled with a gradient background and border to make them visually appealing and interactive.

## JavaScript Functionality

The JavaScript file (script.js) contains the game logic, including event handlers for buttons, game state management, and updates to the game display.

### Game Variables
The let keyword is used to assign the variables in Dragon Slayer RPG because the values are dynamically reassigned as the game goes on.

* let xp = 0;
* let health = 100;
* let gold = 50;
* let currentWeapon = 0;
* let fighting;
* let monsterHealth;
* let inventory = ["stick"];

### Element Selectors
* const button1 = document.querySelector("#button1");
* const button2 = document.querySelector("#button2");
* const button3 = document.querySelector("#button3");
* const text = document.querySelector("#text");
* const xpText = document.querySelector("#xpText");
* const healthText = document.querySelector("#healthText");
* const goldText = document.querySelector("#goldText");
* const monsterStats = document.querySelector("#monsterStats");
* const monsterName = document.querySelector("#monsterName");
* const monsterHealthText = document.querySelector("#monsterHealth");

## Game Data

### Weapons
const weapons = [
  { name: "stick", power: 5 },
  { name: "dagger", power: 30 },
  { name: "axe", power: 50 },
  { name: "longsword", power: 100 },
];

### Monsters
> const monsters = [
>   {
>     name: "slime",
>     level: 2,
>     health: 15,
>   },
>   {
>     name: "fanged beast",
>     level: 8,
>     health: 60,
>   },
>   {
>     name: "dragon",
>     level: 20,
>     health: 300,
>   },
> ];

> ### Locations
> Arrays that contain elements specific for each location.

> const locations = [
>   {
>     name: "town square",
>     "button text": ["Go to shop", "Go to cave", "Fight dragon"],
>     "button functions": [goShop, goCave, fightDragon],
>     text: 'You are in the town square. You see a sign that says "Shop".',
>   },
>   {
>     name: "shop",
>     "button text": [
>       "Buy 10 health (10 gold)",
>       "Buy weapon (30 gold)",
>       "Go to town square",
>     ],
>     "button functions": [buyHealth, buyWeapon, goTown],
>     text: `You enter the shop. A man greets you and says "I sell weapons and health potions, come take a look!".`,
>   },
>   {
>     name: "cave",
>     "button text": ["Fight slime", "Fight fanged beast", "Go to town square"],
>     "button functions": [fightSlime, fightBeast, goTown],
>     text: "You enter the cave. You see some monsters.",
>   },
>   {
>     name: "fight",
>     "button text": ["Attack", "Dodge", "Run"],
>     "button functions": [attack, dodge, goTown],
>     text: "You are fighting a monster.",
>   },
>   {
>     name: "kill monster",
>     "button text": [
>       "Go to town square",
>       "Go to town square",
>       "Go to town square",
>     ],
>     "button functions": [goTown, goTown, easterEgg],
>     text: 'The monster screams "Argh!" as it dies. You gain experience points and find gold.',
>   },
>   {
>     name: "lose",
>     "button text": ["REPLAY?", "REPLAY?", "REPLAY?"],
>     "button functions": [restart, restart, restart],
>     text: "You die. &#x2620;",
>   },
>   {
>     name: "win",
>     "button text": ["REPLAY?", "REPLAY?", "REPLAY?"],
>     "button functions": [restart, restart, restart],
>     text: "You defeat the dragon! YOU WIN THE GAME! &#x1F389;",
>   },
>   {
>     name: "easter egg",
>     "button text": ["2", "8", "Go to town square?"],
>     "button functions": [pickTwo, pickEight, goTown],
>     text: "You find a secret game. Pick a number above. Ten numbers will be randomly chosen between 0 and 10. If the number you choose matches one of the random numbers, you win!",
>   },
> ];

> ### Button Initialization
> Event listeners attached to buttons to initialize functionality.

> * button1.onclick = goShop;
> * button2.onclick = goCave;
> * button3.onclick = fightDragon;

### Functions

### Navigation and Updates
Function for navigating between locations (town square, shop, cave, dragon).

function update(location) {
  monsterStats.style.display = "none";
  button1.innerText = location["button text"][0];
  button2.innerText = location["button text"][1];
  button3.innerText = location["button text"][2];
  button1.onclick = location["button functions"][0];
  button2.onclick = location["button functions"][1];
  button3.onclick = location["button functions"][2];
  text.innerHTML = location.text;
}

function goTown() {
  update(locations[0]);

function goShop() {
  update(locations[1]);
}

function goCave() {
  update(locations[2]);
}

### Shop Functions
Functions for buying health in the shop.

function buyHealth() {
  if (gold >= 10) {
    gold -= 10;
    health += 10;
    goldText.innerText = gold;
    healthText.innerText = health;
  } else {
    text.innerText = `You do not have enough gold to buy health. \nThe shopkeeper says, "Next time, come back with enough gold!".`;
  }
}

Function for buying weapons in the shop.

function buyWeapon() {
  if (currentWeapon < weapons.length - 1) {
    if (gold >= 30) {
      gold -= 30;
      currentWeapon++;
      goldText.innerText = gold;
      let newWeapon = weapons[currentWeapon].name;
      text.innerText = "You now have a " + newWeapon + ".";
      inventory.push(newWeapon);
      text.innerText += " In your inventory you have: " + inventory;
    } else {
      text.innerText = `You do not have enough gold to buy a weapon. \nThe shopkeeper says, "Come back when you have more gold!". `;
    }
  } else {
    text.innerText = `"You already have the most powerful weapon!", the shopkeeper said. "I can buy some of your older weapons, if you want."`;
    button2.innerText = "Sell weapon for 15 gold";
    button2.onclick = sellWeapon;
  }
}

Function for selling weapons in the shop; available only if player has bought the most powerful weapon.

function sellWeapon() {
  if (inventory.length > 1) {
    gold += 15;
    goldText.innerText = gold;
    let currentWeapon = inventory.shift();
    text.innerText = "You sold a " + currentWeapon + ".";
    text.innerText += " In your inventory you have: " + inventory;
  } else {
    text.innerText = `"Don't sell your only weapon!", said the shopkeeper. "You better keep that for your own safety."`;
  }
}

### Combat Functions
Function for initializing combat sequences with monsters.

function fightSlime() {
  fighting = 0;
  goFight();
}

function fightBeast() {
  fighting = 1;
  goFight();
}

function fightDragon() {
  fighting = 2;
  goFight();
}

function goFight() {
  update(locations[3]);
  monsterHealth = monsters[fighting].health;
  monsterStats.style.display = "block";
  monsterName.innerText = monsters[fighting].name;
  monsterHealthText.innerText = monsterHealth;
}

Functions for calculating if player attack hits monster and the amount of damage dealt based on currently equipped weapon.

function attack() {
  text.innerText = "The " + monsters[fighting].name + " attacks.";
  text.innerText +=
    " You attack it with your " + weapons[currentWeapon].name + ".";
  health -= getMonsterAttackValue(monsters[fighting].level);
  if (isMonsterHit()) {
    monsterHealth -=
      weapons[currentWeapon].power + Math.floor(Math.random() * xp) + 1;
  } else {
    text.innerText += " You miss.";
  }
  healthText.innerText = health;
  monsterHealthText.innerText = monsterHealth;
  if (health <= 0) {
    lose();
  } else if (monsterHealth <= 0) {
    if (fighting === 2) {
      winGame();
    } else {
      defeatMonster();
    }
  }
  if (Math.random() <= 0.1 && inventory.length !== 1) {
    text.innerText += " Your " + inventory.pop() + " breaks.";
    currentWeapon--;
  }
}

Function for calculating monster’s attack damage based on their level.

function getMonsterAttackValue(level) {
  const hit = level * 5 - Math.floor(Math.random() * xp);
  console.log(hit);
  return hit > 0 ? hit : 0;
}

Function for determining if monster is hit and damaged by player attack.
function isMonsterHit() {
  return Math.random() > 0.2 || health < 20;
}

Function for evading a monster attack when choosing the “Dodge” button.
function dodge() {
  text.innerText = "You dodge the attack from the " + monsters[fighting].name;
}

Function for calculating gold and XP rewards from defeating a monster.
function defeatMonster() {
  gold += Math.floor(monsters[fighting].level * 6.7);
  xp += monsters[fighting].level;
  goldText.innerText = gold;
  xpText.innerText = xp;
  update(locations[4]);
}

Functions that updated player location when winning or losing a fight.
function lose() {
  update(locations[5]);
}
If the player reaches zero Health, the game ends with a “You die” text message and the only buttons available are bound to the restart function.
function winGame() {
  update(locations[6]);
}
If the player defeats the dragon, the game ends with the message "You defeat the dragon! YOU WIN THE GAME”. All the buttons available will then be bound to the restart function.

### Utility Functions
Function for resetting the game to their default values.

function restart() {
  xp = 0;
  health = 100;
  gold = 50;
  currentWeapon = 0;
  inventory = ["stick"];
  goldText.innerText = gold;
  healthText.innerText = health;
  xpText.innerText = xp;
  goTown();
}

Functions for initializing the secret (easter egg) event where the player can either win gold or lose health.

The easter egg activates when you select one of the three “Return to town” buttons after defeating a monster. You will get to choose between two numbers, each one giving you either (a) 20 gold or (b) -10 health points. If you have exactly 10 health and receive the 10 damage from the easter egg, death condition applies and you lose. Otherwise, the game continues as usual.

function easterEgg() {
  update(locations[7]);
}

function pickTwo() {
  pick(2);
}

function pickEight() {
  pick(8);
}

function pick(guess) {
  const numbers = [];
  while (numbers.length < 10) {
    numbers.push(Math.floor(Math.random() * 11));
  }
  text.innerText = "You picked " + guess + ". Here are the random numbers:\n";
  for (let i = 0; i < 10; i++) {
    text.innerText += numbers[i] + "\n";
  }
  if (numbers.includes(guess)) {
    text.innerText += "Right! You win 20 gold!";
    gold += 20;
    goldText.innerText = gold;
  } else {
    text.innerText += "Wrong! You lose 10 health!";
    health -= 10;
    healthText.innerText = health;
    if (health <= 0) {
      lose();
    }
  }
}