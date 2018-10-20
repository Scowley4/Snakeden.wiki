# Architecture

### DOCUMENT PURPOSE: 

Detail the general structure of top-level systems and their interactions. Provides documentation for our choices in technology and tools. Includes a description of how our processes will work towards project success.

### PROJECT PURPOSE:

Create a game in Python heavily based on the original Super Mario Bros. game from Nintendo. We intend to provide the player with an authentic Mario Bros. experience while improving features such as multiplayer and general level design. Time permitting, we will include additional games such as Chutes and Ladders and a Space-Invaders style game all connected to a unified interface that allows the gamer to choose which game they would like to play.

### TOP LEVEL ARCHITECTURE:

![Architecture Chart](https://github.com/Scowley4/Snakeden/blob/master/charts/architecture.png)

### TECHNOLOGIES:

Pygames Python library: This includes basic classes and methods for creating windows, recognizing key presses, and drawing objects.
Tiled: A tile-based map creation tool that allows us to quickly generate and load levels and objects into our game. This will provide us a simple and unified framework for creating many levels without doing a frustrating amount of hard-coding.
GitHub: pretty self explanatory, version control is important.
YouTube tutorials: We aren’t trying to reinvent the wheel, we are just trying to create a solid product based off of what people smarter than us have done before. Tutorials give us direction and ideas for designing our systems.

### CODING STANDARDS AND GUIDELINES:

As is the industry standard, we will use the guidelines found in the PEP-8 specification found here: https://www.python.org/dev/peps/pep-0008/

### GAME DESIGN PRINCIPLES:

Most of the game design principles we are focusing on have already been pretty clearly executed by our predecessors at Nintendo. That being said, we want place additional emphasis on finding secrets/easter eggs that our team has added to levels. We also want to give the player more options for customization in regards to character appearance, music choices, and enemy appearances. Further, we will allow the physics of the game (variables such as gravity) to be modified to let the player customize his or her own experience

### POTENTIAL PROBLEMS:

- Handling the gravity properly, for example jumping should decrease gravity rather than increase velocity only.
- Unfamiliarity with Tiled map editor and incorporating its API into our own level development