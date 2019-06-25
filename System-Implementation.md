Below is a simplified UML diagram of the whole system. This diagram is simplified because the details of the classes have been omitted.

[![Alt Description](https://github.com/tom277/Java_Zelda_game/blob/master/Wiki/UMLOverview.png)](https://github.com/uoa-cs302/2019-Java-Group14/blob/master/Wiki/UMLOverview.png)

Classes were used to implement most in-game components, and were made in a way that reflects their purpose. For instance, everything in the game that the player could collide with inherits from the Tangible class. From this class, there is the Obstruction class for unmovable obstacles, and the Being class to describe the basic attributes of creatures in the game. Furthermore, the Boss class inherits from the Baddy class (which in turn inherits from the Being class) so that there is minimal repetition of code when describing similar properties between the two.

One particular example of OOP design is the Tangible class hierarchy. Every component in the game is a tangible because each of them has some commonalities. This hierarchy can be seen in the image below. Please note some Object sub-classes have been omitted for simplicity. 

[![Alt Description](https://github.com/uoa-cs302/2019-Java-Group14/blob/master/Wiki/Untitled%20Diagram%20(1).png)](https://github.com/uoa-cs302/2019-Java-Group14/blob/master/Wiki/Untitled%20Diagram%20(1).png)


The software architecture was made to be MVC compliant, read more on this on the [software architecture page.](https://github.com/uoa-cs302/2019-Java-Group14/wiki/Software-Architecture)