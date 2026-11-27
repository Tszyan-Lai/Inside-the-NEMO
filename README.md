# Inside-the-NEMO
> An interactive shape-recognition game developed with Microsoft MakeCode Arcade, exploring how simple gameplay can encourage visual recognition, attention and problem-solving.

> Live demo [_here_](https://arcade.makecode.com/S24543-72213-50871-39110). 


## Table of Contents
* [General Info](#general-information)
* [Technologies Used](#technologies-used)
* [Features](#features)
* [Game Mechanics](#game-mechanics)
* [Setup](#setup)
* [Technical Implementation](#technical-implementation)
* [Screenshots](#screenshots)
* [Project Status](#project-status)
* [Future Improvement](#future-improvement)
* [Acknowledgements](#acknowledgements)


## General Information
Inside the "NEMO" is an interactive game project inspired by the Korean word "네모" (NEMO), meaning square or rectangle.
The project features a game called Shape Match Challenge, which focuses on recognising basic geometric shapes through a multiple-choice format.
Players are presented with a target shape and must identify the matching shape from three possible options.
The game aims to provide an accessible and engaging experience for children learning basic shapes and older adults through activities involving visual recognition, attention and decision-making.


## Technologies Used
- Microsoft MakeCode Arcade – Game development platform.
- MakeCode Arcade Python – Programming language environment.
- Pixel-based image creation – Drawing geometric shapes using image functions.
- Sprite system – Displaying shapes and interactive selection indicators.


## Features
List the ready features here:
- Shape Recognition: Identify circles, squares and triangles.
- Randomised Questions: Target shapes and correct answer positions are randomly generated.
- Multiple-choice Gameplay: Select the matching shape from three options.
- Interactive Navigation: Move between answer options using directional controls.
- Visual Selection Indicator: A rectangular outline highlights the selected answer.
- Scoring System: Earn 10 points for correct answers and lose 5 points for incorrect answers.
- Life System: Start with three lives, losing one for every incorrect answer.
- Round Progression: Complete 10 rounds to reach the final result.
- Win/Lose Feedback: Receive feedback based on the final score and remaining lives.


## Game Mechanics
The game consists of 10 rounds, with three answer options presented in each round.


### How It Works
1. A target shape appears at the top of the screen.
2. Three possible answer shapes appear below it.
3. Players use the left and right arrow keys to navigate between the options.
4. The selected answer is highlighted by a rectangular outline.
5. Press the A button to confirm the selection.
6. The game provides feedback and updates the score and remaining lives.
7. A new question is generated if the game continues.


### Scoring System
| Action | Score / Lives |
|---|---|
| Correct answer | +10 points |
| Incorrect answer | -5 points, -1 life |
| Starting lives | 3 |
| Total rounds | 10 |
| Winning score | 70 points |


### Winning Conditions
Players must achieve a final score of at least 70 points to win.
The game ends immediately if the player runs out of lives.
If all 10 rounds are completed, the final score determines whether the player wins or loses.


### Available Shapes
- Circle
- Square
- Triangle

  
### Control
| Button | Function |
|---|---|
| Left Arrow | Move to the previous answer option |
| Right Arrow | Move to the next answer option |
| A Button | Confirm the selected answer |


## Setup
The game is developed using Microsoft MakeCode Arcade.
- Visit Microsoft MakeCode Arcade.[_here_](https://arcade.makecode.com/)
- Download the file in **My Project** and open the project in the MakeCode Arcade editor.
- Import the project file or enter the provided source code in the Python editor.
- Run the game using the built-in simulator.
- Follow the on-screen instructions to play.


## Technical Implementation
The game uses several programming techniques to create its interactive experience.
- Random number generation: randint() generates target shapes and random answer positions.
- Image creation: image.create() and pixel-based drawing functions create the geometric shapes.
- Sprite management: Sprites display the target, answer options and selection indicator.
- Global variables: Track the player's score, remaining lives, selected option and current round.
- Event handling: Controller button events respond to player input.
- Conditional statements: Check answers, update scores and determine game outcomes.
- Functions: Organise reusable game processes, including new_question() and update_selection().


## Screenshots

### Start Screen
![Start Screen](Screenshots/start-screen.png)

### Gameplay
![Main Gameplay](Screenshots/gameplay.png)

### Correct Answer
![Correct Answer Feedback](Screenshots/correct-answer.png)

### Incorrect Answer
![Incorrect Answer Feedback](Screenshots/incorrect-answer.png)

### Game Over
![Game Over](Screenshots/game-over.png)


## Project Status
Project is: Prototype / In Development

This project is developed as part of a game design and development assignment.
The current prototype includes the core gameplay loop, randomised shape questions, interactive controls, scoring and life systems, and win/lose conditions.


## Future Improvement
Potential areas for further development include:
- Introducing additional geometric shapes.
- Improving visual feedback and animations.
- Refining the interface for different age groups and accessibility needs.
- Adding different difficulty levels.
- Conducting further usability testing and gathering player feedback.


## Acknowledgements
- Inspired by Tetris and traditional physical puzzle toys.
- Developed using Microsoft MakeCode Arcade.
- README template by [@flynerdpl](https://www.flynerd.pl/)
