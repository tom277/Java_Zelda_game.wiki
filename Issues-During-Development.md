### Model & Controller
The MVC architecture can be a very helpful model to follow, but presents many challenges. The view aspect of MVC has been relatively straight forward, but we experienced difficulty with determining what should be in the controller and what should be in the model.

For instance, it seemed logical that the 'baddies' should have AI that are separate from the properties of the Baddy class. However, much of the AI functionality required parameters such as the dimensions, location, and health of the enemy. These parameters were in the Baddy class, and so the two classes ended up being quite dependent on each other. Since the Baddy class was part of the model and the AI (BasicAI) was closely related, and during development they were all part of the model. To achieve better MVC compliance, we decided to make the AI independent of the Baddies, and move the AI classes to the controller.

### Git and Merging
Git is a powerful tool for collaborative software projects, but the process of merging caused frequent issues. At first, each time we merged there would be massive issues with merging as we would have both been working on similar tasks, editing the same files. Some bugs that this caused were so hard to find that we'd have to bring our laptops together and go through the files line by line until the problem was resolved. 

These problems were preventable, however. We decided that it'd be better to work on different aspects of the project at the same time, and this paid off in the long run. There were far less merging issues afterwards and reduced the time that would have been unnecessarily spent on fixing merge conflicts.

## Suitability of Tools

The project required us to use raw Java to create the game, which has many pros and cons. Java is a well-regarded object oriented language and is therefore a good fit for teaching purposes, but this comes at a detriment of the game quality produced. To make a commercially feasible game within the time constraints for this project, industry-standard game development tools such as Unity or Unreal Engine would be a better choice for the production of video games.

In the context of using Java as a teaching tool, it is worthwhile because it is cross platform and is one of the most commonly used programming languages in the industry.