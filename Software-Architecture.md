## Object-Oriented Design

In this object-oriented design project, we faced many design decisions regarding the structure and components of classes, and the way they interact with each other. These included the use of objects, classes, and inheritance to achieve low coupling and high cohesion.

To achieve low coupling, separate entities should have as little interdependence as possible. The properties of a class would be restricted to private if no other class should be able to change it directly. If these properties were to be updated, get and set methods would be available to adjust those properties in a controlled way. For example, the Weapon class has get methods relating to speed, range, price, and name, so that other classes can obtain this information for specific instances, and hence exhibit low coupling.

To achieve high cohesion, each class should have a distinctive purpose, and contain all the necessary functionality and methods to achieve that purpose. An example of how this was achieved in our project is how the properties of the Baddy class was separate from the AI class that made the decisions for the AI. The Baddy class contains the properties such as health points, its weapon, and the images used, but the AI is kept separate as its functionality should not directly affect the properties of the Baddy.

## Software Development Methodology

The Agile software methodology was used to ensure that working, testable code produced throughout the development of the game, and that this code was pushing the game in the right direction. Throughout the development of the project we've used Trello to keep a backlog of tasks and prioritize them. See it [here.](https://trello.com/b/QxABrxEM/zelda-game)

By doing small iterations and testing our game consistently, we could determine what needs to be changed, and what would be the most important feature to implement next.

## Software Architecture Competence

Our software architecture is written to a semi-professional standard because we've written it with MVC compliance in mind.  :1st_place_medal:

The architecture consists of a view component which controls the visible user interface and the rendering of in-game elements. The view consists of many classes which render different elements of the game, including separate panels (e.g. main menu, settings menu, the game).
The controller handles in-game logic, and provides the output to the model. In some cases it was difficult to separate what should be in controller or model to achieve high cohesion, and this challenge is discussed in the [issues during development page](https://github.com/uoa-cs302/2019-Java-Group14/wiki/Issues-During-Development)

Picture of our Trello page:
![](https://github.com/tom277/Java_Zelda_game/blob/master/Wiki/trello%20snip.PNG)


