# General Information

## Entity Number/Name
The Traversal Info tab requires you to enter a number of the entity. This number is padded to 6 decimal places, and appended to the entity name. For example, creating traversal info for an Imp with the entity number 13, generate an entity named `mod_info_traversal_000013_imp`. This number is automatically incremented by 1 after each entity generated. If no number is given, then it will be automatically set to 0. Since `idTraversalInfo` are small self contained entities, that are generated in bulk (sometimes in the hundreds, if not a thousand, when accounting for all demons types + reciprocal traversals), an incrementing number is the easiest way to uniquely name them.

The other tabs require you to enter a name for the entity, instead of a number. This string is appended to the entity name, followed by the demon type if applicable, and an incrementing letter for every subsequent entity. For example, creating two `idInfoPath` with the name "wowee_full_auto" gives you `mod_info_path_wowee_full_auto_a` and `mod_info_path_wowee_full_auto_b`. Since these entities are not going to be generated in such large quantities, and are likely used for more specific situations, giving the entity a proper name is a better way to distinguish them from each other. Additionally, these entities are often chained together, so an incrementing letter helps to differentiate each entity in the chain (though in hindsight, this limits the quantity of entities in a chain to 26).

## Inputting Coordinates
Coordinates are entered in the format `x y z`, and in the case of the Dedicated Traversal Chain tab, `x y z yaw`. The intended use is for you to stand where you want an entity to be, enter `where` in the console (or have it bound to a key), and then paste into the coordinate field in question. The program assumes you are using the default `pm_NormalViewHeight` value of 1.65735, and automatically subtracts it from your z-values when making entities. At the time of writing, this value is hardcoded and can't be changed in a config file, like you could with the old Py version.

## Animation Selection
Generally, there are no hard restrictions for what animation to use where, as the animations are scaled to cover the physical distance of the traversal. The main consideration when choosing an animation, is so that it matches the ratio of horizontal to vertical distance, and also approximately matching the actual distance travelled, so that the demons looks right when using the traversal entity. My rule of thumb is distances that are player height or smaller, use `100`, which distances around Tyrant height use `1000` (subjective).

**General Use Cases (Subjective)**
* `ledge_down`/`ledge_up` - Majority of the travel is vertical
* `rail_down`/`rail_up` - Majority of the travel is vertical, but for when there is a railing at the ledge
* `jump_forward` - Majority of the travel is horizontal
* `jump_forward_AAA_down_BBB`/`jump_forward_AAA_up_BBB` -  There is a notable amount of horizontal and vertical travel (does not have to be a 1:1 ratio)

**Examples**
* Horizontal delta is +10, vertical delta is -2
	* Even though there is some vertical distance being covered, a `jump_forward` animation is still the best fit.
* Horizontal delta is +10, vertical delta is -6
	* Ideally (subjective) you would use a `jump_forward_AAA_down_BBB` style animation
	* However, you can still use a `jump_forward_500` animation in this scenario
* Horizontal delta is +6, vertical delta is -20; jumping down a ledge
	* You would still use a `ledge_down` animation here, even if there is a notable amount of horizontal travel
The main exception to all this, is if the animation goes in the opposite direction of the traversal, such as a `rail_down` animation being used to go up a ledge. In this scenario, the traversal entity would not work.

## Monster Type Selection
Not much to say. At least one monster type needs to be selected, for the first two tabs anyways, in order to make an entity. You can pick individual demons, or select a preset. Using a preset ignores any of the individual selections made. Note that all of the Misc. demons are excluded from every preset.


# Entity Generation Tabs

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

### Link Animations
**Imp**
Traversal chains placed on walls/poles should have their coordinates grabbed while facing towards said surface.

**Arachnotron**
Traversal chains placed on walls should have their coordinates grabbed while facing away from said surface. Traversal Chains placed on ceilings don't have this restriction.