## Welcome to the Narrāre wiki!

Included here is a guide on how to use the Narrāre framework. This wiki is a work in progress, but more information can be found within the source code of the template itself!

### Getting Started

Most of Narrāre's internal logic is housed within the Narrāre Core folder. You will probably not need to modify anything in there unless you are making fundamental changes to Narrāre. Exposed to the user are the [Narrare Global Script](https://github.com/RebUnderwood/Narrare/wiki/Narrare-Global-Script), the Room and Map classes, and the Prompt and InputRequest classes, which will be basic building blocks of your game.

Additionally, in the Root folder of the project is a folder called Scripts. This contains three scripts by default: Commands, Data, and Interactables. These you *should* modify, as they are integral to the logic of your game. Commands defines what commands will be available for the player to use; Data will contain any variables you need to track game state; and Interactables defines all the things within the game that can be interacted with and how.