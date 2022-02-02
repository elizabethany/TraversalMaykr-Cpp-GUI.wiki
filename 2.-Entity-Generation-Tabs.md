## Traversal Info
Creates `idInfoTraversal` entities, which have a start & end point, and an animation that the demon will use to go from the start to the end. Used for jumping up/down ledges, crossing gaps, etc.

1. Set a starting number for the entity
2. Enter the coordinates for the start point of the traversal in "Start Coordinates"
	* Requires `x y z` values
3. Use the dropdown menu to pick the animation you want the demon to use to get from the start point to the end point
4. Enter the coordinates for the end point of the traversal in "Destination Coordinates"
5. Select the monster types you want
6. Select "Create Reciprocal Traversal" if you want
    * It will make another set of traversals, using the start coords as the destinations & vice versa, and also reversing the given animation. The reciprocal entity will have `_r` appended to its name
7. Click "Generate Traversals"
	
The "Delta Values" section displays the delta between the x, y, z coordinates, as well as the total horizontal distance. You can use these values to gauge which animation to use.

## Traversal Chain (General)

Creates `idInfo_TraversalChain` and `idInfo_TraversalPoint` entities. These function like `idInfoTraversal` entities, except that you can chain multiple points together.

1. Set a name for the entity.
2. Enter the coordinates for the traversal chain in "Traversal Chain Coordinates". The first traversal chain serves as the starting point in the chain.
	* Requires `x y z` values
3. Use the dropdown menu to pick the animation you want the demon to use to get from the current point to the next point.
4. Click "Add Traversal Chain" and the coords and animation you entered will show in the list below.
5. Repeat steps 2-4 if you want to add more points to the chain.
6. Enter the coordinates for the end point of the traversal chain in "Destination Coordinates"
7. Select the monster types you want
8. Select "Create Reciprocal Traversal Chain" if you want
    * It will make another set of traversal chains, using the start coords as the destinations & vice versa, reversing the order of midpoints, and also reversing the given animations. The reciprocal entity will have `_r` appended to its name
9. Click "Generate Traversal Chains"

## Traversal Chain (Dedicated)

Creates `idInfo_TraversalChain` and `idInfo_TraversalPoint` entities. These function like `idInfoTraversal` entities, except that you can chain multiple points together. This tab differs from the General one by allowing for idle animations to be selected, as well as demon specific animations. Only for the Imp and Arachnotron.

1. Set a name for the entity.
2. Enter the coordinates for the traversal chain in "Traversal Chain Coordinates". The first traversal chain serves as the starting point in the chain.
	* Requires `x y z yaw` values
3. Use the first dropdown menu to pick the animation you want the demon to use to get from the current point to the next point.
4. Use the second dropdown menu to pick the animation idle animation you want to use at this traversal chain. Picking an idle animation allows this entity to be used as a hangout.
5. Click "Add Traversal Chain" and the coords and animation you entered will show in the list below.
6. Repeat steps 2-4 if you want to add more points to the chain.
7. Enter the coordinates for the end point of the traversal chain in "Landing Coordinates"
8. Click "Generate Traversal Chain"