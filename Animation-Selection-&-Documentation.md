Generally, there are no hard restrictions for what animation to use where, as the animations are scaled to cover the physical distance of the traversal. The main consideration when choosing an animation, is so that it matches the ratio of horizontal to vertical distance, and also approximately matching the actual distance travelled, so that the demons looks right when using the traversal entity. My rule of thumb is distances that are player height or smaller, use `100`, which distances around Tyrant height use `1000` (subjective).

## General Use Cases (Subjective)
* `ledge_down`/`ledge_up` - Majority of the travel is vertical
* `rail_down`/`rail_up` - Majority of the travel is vertical, but for when there is a railing at the ledge
* `jump_forward` - Majority of the travel is horizontal
* `jump_forward_AAA_down_BBB`/`jump_forward_AAA_up_BBB` -  There is a notable amount of horizontal and vertical travel (does not have to be a 1:1 ratio)

## Examples
* Horizontal delta is +10, vertical delta is -2
	* Even though there is some vertical distance being covered, a `jump_forward` animation is still the best fit.
* Horizontal delta is +10, vertical delta is -6
	* Ideally (subjective) you would use a `jump_forward_AAA_down_BBB` style animation
	* However, you can still use a `jump_forward_500` animation in this scenario
* Horizontal delta is +6, vertical delta is -20; jumping down a ledge
	* You would still use a `ledge_down` animation here, even if there is a notable amount of horizontal travel

The main exception to all this, is if the animation goes in the opposite direction of the traversal, such as a `rail_down` animation being used to go up a ledge. In this scenario, the traversal entity would not work.