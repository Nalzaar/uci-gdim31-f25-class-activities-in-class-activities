# in-class-activities
## Devlogs
### W1
1. After moving the camera off of the Cat GameObject, the camera stays in place when running the game. When it was a child of the Cat, it's position was bound to the position of the cat.
2. https://nalzaar.itch.io/w1-in-class-activity

### W2
1. The r, g, and b variables are floats instead of ints, bools, and strings because the numbers they have to deal with are decimals numbers. Ints are used for whole numbers and wouldn't be able to take the exact values that are required. Bools just deem if certain conditions are true or false, while strings are meant moreso for text.
2. The _bounce variable is an int instead of a float, bool, or string because the code makes use of math and it increments by 1, which is a whole number. Bools and strings aren't used for the same reasons specified above. Andd float isn't used because it isn't necessary as the variable keeps track of whole numbers.
3. It said that it expected a semicolon. That is probably because to end a line of code, a semicolon is necessary to end the statement.

### W3
Table #4

Activity 1:
1. The parameters of this method would be the current friendship level which would be either a 'int' or 'float' depending on the the types of numbers used, and the flag that tells you whether or not the player knows the character’s secret which would have to be a bool to test whether it's true or false. Considering that the goal of this method is to get a text response, the return type should be a 'string'.
2. The parameters of this method would be the sanity level which would either be a 'int' or 'float' depending on the the types of numbers used. The return type would be a 'void' as the method doesn't need any output.
3. The parameters of this method would be the time which would either be a 'int' or 'float' depending on the the types of numbers used. The return type would be a 'bool' as the method wants to test if the key was pressed on time or not.

Activity 2:
The class is like a recipe for a taco, while the component is the final version of a complete taco. The member variables are ingredients that can change how the final product will look and taste, while the methods are the individual instructions on the recipe.

Activity 3:
I think the balls get extremely bright if they bounce too many times because their color changes based on their speed, and said speed increases with each bounce.

### W4
Table #14
1. I added Rigidbodies to both the Cat and the Soccer Ball considering they were the only objects that needed to move. For IsTrigger, you need a way to keep track of goals made, so the goal post has it on, while the other two objects need to make contact and so they have it off.
2. I accidentally put the points to update to the time value instead of giving the time text the value and just needed to fix that. The other issue I had was knowing how to use methods.

### W6
The member variables this class needs are the same four that CatW5 has, but also a member variable for targeting. The methods this class needs are the Start() and Update() methods. The Start() method should tell the Deer what to target while the Update() should have it continuously going after its target.

### W7
General C# Coding Category
https://docs.google.com/document/d/1R_bArpdyWDk7oLt_Y6eFAooJNsrQ6vkbxEgePz7vyaA/edit?tab=t.0

1. The member variables that this class needs are a variable for speed, a transform, and a bool to control whether the bat should be chasing or not.
2. The methods this class needs are Update(), and two to control the chasing.
3. Update() is used to check and make the bats chase the player, one of the other methods starts the chase while the other method ends it.

### W9
https://docs.google.com/drawings/d/1KdSMfisJHSOCmnhWZA1Yf9HYNbidoKUdF6Uc06t3BdI/edit
- Worked on setting up a basic environment.
- Started writing code for instructions that I instantly understood.

### W10
<img width="518" height="449" alt="Screenshot 2026-11-30 175745" src="https://github.com/user-attachments/assets/674f63ab-c32a-4dfd-9ec5-bf5eae8749bc" />

Was working on the things I didn't complete for Milestone 1. Managed to get the kicks to display force, but there are still some issues tied to them. Also got the UI for the required items up, just couldn't get the check to work just yet.

## Open-Source Assets
### W1
- Animals: https://assetstore.unity.com/packages/3d/characters/animals/animals-free-animated-low-poly-3d-models-260727 
- Low-poly environment: https://assetstore.unity.com/packages/3d/environments/landscapes/low-poly-simple-nature-pack-162153 
