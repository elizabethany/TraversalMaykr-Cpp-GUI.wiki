# General Information

## Animation Selection
Generally, there are no hard restrictions for what animation to use where, as the animations are scaled to cover the physical distance of the traversal. The main consideration when choosing an animation, is so that it matches the ratio of horizontal to vertical distance, and also approximately matching the actual distance travelled, so that the demons looks right when using the traversal entity.

**General Use Cases (Subjective)**
* `ledge_down`/`ledge_up` - Majority of the travel is vertical
* `rail_down`/`rail_up` - Majority of the travel is vertical, but for when there is a railing at the ledge
* `jump_forward` - Majority of the travel is horizontal
* `jump_forward_AAA_down_BBB`/`jump_forward_AAA_up_BBB` -  There is a notable amount of horizontal and vertical travel (does not have to be a 1:1 ratio)

**Examples**
* Horizontal delta is +10, vertical delta is -2
	* Even though there is some vertical distance being covered, a `jump_forward_500` animation can still be used.
* Horizontal delta is +10, vertical delta is -6
	* Ideally (subjective) you would use a `jump_forward_500_down_300` style animation
	* However, you can still use a `jump_forward_500` animation in this scenario
* Horizontal delta is +6, vertical delta is -20; jumping down a ledge
	* You would still use a `ledge_down_1000` animation here, even if there is a notable amount of horizontal travel
The main exception to all this, is if the animation goes in the opposite direction of the traversal, such as a `rail_down` animation being used to go up a ledge. In this scenario, the traversal entity would not work.

# Entity Generation Tabs

## Traversal Info
Creates `idInfoTraversal` entities, which have a start & end point, and an animation that the demon will use to go from the start to the end. Used for jumping up/down ledges, crossing gaps, etc.

1. Set a starting number for the entity
2. Enter the coordinates for the start point of the traversal in "Start Coordinates"
	* Requires x y z values
3. Use the dropdown menu to pick the animation you want the demon to use to get from the start point to the end point
4. Enter the coordinates for the end point of the traversal in "Destination Coordinates"
5. Select the monster types you want
6. Select "Create Reciprocal Traversal" if you want
    * It will make another set of traversals, using the start coords as the destinations & vice versa, and also reversing the given animation. The reciprocal entity will have `_r` appended to its name
7. Click "Generate Traversals"
	
The "Delta Values" section displays the delta between the x, y, z coordinates, as well as the total horizontal distance. You can use these values to gauge which animation to use.

## Traversal Chain

Creates `idInfo_TraversalChain` and `idInfo_TraversalPoint` entities. These function like `idInfoTraversal` entities, except that you can chain multiple points together.

1. Set a name for the entity.
2. Enter the coordinates for the traversal chain in "Traversal Chain Coordinates". The first traversal chain serves as the starting point in the chain.
	* Requires x y z values
3. Use the dropdown menu to pick the animation you want the demon to use to get from the current point to the next point.
4. Click "Add Traversal Chain" and the coords and animation you entered will show in the list below.
5. Repeat steps 2-4 if you want to add more points to the chain.
6. Enter the coordinates for the end point of the traversal chain in "Destination Coordinates"
7. Select the monster types you want
8. Select "Create Reciprocal Traversal Chain" if you want
    * It will make another set of traversal chains, using the start coords as the destinations & vice versa, reversing the order of midpoints, and also reversing the given animations. The reciprocal entity will have `_r` appended to its name
9. Click "Generate Traversal Chains"