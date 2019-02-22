# Feature: Captain's Quarters
## Card:
As a user, I want to have "captain's quarter" spot, so that the opponent's ship sunk automatically after the spot is hit.
## Conversation:
* The sonar pulse is not effective to captain's quarter.
* For minesweeper, player only need to hit once to sink it.
* For battleships and destroyers, player needs to hit the same spot twice to consider as "hit".
* For battleships and destroyers, the quarters is marked as missed the first time it is hit.
## Confirmation:
* The opponent hits player's captain's quarter of minesweeper once.
* Player's ship sunk.
* The opponent hits player's captain's quarter of battleships or destroyers twice.
* Player's ship sunk.

# Feature: Sonar Pulse
## Card:
As a user,I want to have an ability to reveal opponent's ship in a specified area, after one of their ship sunk, so that I can attack more accurately.
## Conversation:
* The Sonar Pulse ability only available after successfully sinking the first opponent's ship.
* Each player gains total of 2 Sonar pulses in a game. after meeting the first ship sunk requirement.
* The Sonar Pulse will reveal location of all opponent's ship in a specified area.
* It does not reveal the captain's quarter of opponent's ship.
## Confirmation:
* The player successfully sunk one of opponent's ship
* Player gains 2 Sonar Pulses.
* Player used Sonar Pulse, opponent's ship location revealed.(Free spots in grey and ships in black)