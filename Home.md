### Traversal Info
Creates `idInfoTraversal` entities.
1. Enter the coordinates for the start point of the traversal in "Start Coordinates"
2. Use the "Animation to Destination" dropdown menu to pick the animation you want the demon to use to get from the start point to the end point
3. Enter the coordinates for the end point of the traversal in "Destination Coordinates"
4. Set an starting number for the entity, and select the monster types you want
5. Select "Create Reciprocal Traversal" if you want
    * It will make another set of traversals, using the start coords as the destinations & vice versa, and also reversing the given animation. The reciprocal entity will have `_r` appended to its name
6. Then click "Generate Traversals"
	
The "Delta Values" section displays the delta between the x, y, z coordinates, as well as the total horizontal distance.