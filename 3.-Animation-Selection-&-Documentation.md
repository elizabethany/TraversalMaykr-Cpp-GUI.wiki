# Common Animations

Generally, there are no hard restrictions for what animation to use where, as the animations are scaled to cover the physical distance of the traversal. The main consideration when choosing an animation, is so that it matches the ratio of horizontal to vertical distance, and also approximately matching the actual distance travelled, so that the demons looks right when using the traversal entity. My rule of thumb is distances that are player height or smaller, use `100`, which distances around Tyrant height use `1000` (subjective).

## General Use Cases (Subjective)
* `ledge_down`/`ledge_up` - Majority of the travel is vertical
* `rail_down`/`rail_up` - Majority of the travel is vertical, but for when there is a railing at the ledge
* `jump_forward` - Majority of the travel is horizontal
* `jump_forward_AAA_down_BBB`/`jump_forward_AAA_up_BBB` -  There is a notable amount of horizontal and vertical travel (does not have to be a 1:1 ratio)

### Examples
* Horizontal delta is +10, vertical delta is -2
	* Even though there is some vertical distance being covered, a `jump_forward` animation is still the best fit.
* Horizontal delta is +10, vertical delta is -6
	* Ideally (subjective) you would use a `jump_forward_AAA_down_BBB` style animation
	* However, you can still use a `jump_forward_500` animation in this scenario
* Horizontal delta is +6, vertical delta is -20; jumping down a ledge
	* You would still use a `ledge_down` animation here, even if there is a notable amount of horizontal travel

The main exception to all this, is if the animation goes in the opposite direction of the traversal, such as a `rail_down` animation being used to go up a ledge. In this scenario, the traversal entity would not work.

# Link Animations
## Imp
Traversal chains placed on walls/poles should have their coordinates grabbed while facing towards said surface.

### `wallclimbright` (`wallclimbleft` is the same, but mirrored)
* `wcr_climb_right_250_wcr` - Wall climbing to the right, horizontally. Chain multiple of these for continuous wall climbing to the right.
* `wcr_jump_down_right_250` - Transitioning from a wall climb to the right, to jumping straight down to the floor

### `wallclimb`
* `wc_climb_250_wc` - Wall climbing straight up. Chain multiple of these together for continuous climbing upwards.
* `wc_climb_up_250_to_pch` -  Wall climbing straight up and transitioning to a perch.
* `wc_climb_up_250_turn_180_to_pch` - Wall climbing straight up and transitioning to a perch, turning 180°.
* `wc_climb_up_ledge_250` - Wall climb straight up and transition to going up a ledge.
* `wc_into_wl` - Upwards wall climb into left wall climb.
* `wc_into_wr` - Upwards wall climb into right wall climb.
* `wc_jump_back_AAA_wc` - From wall climb, jump back into another wall climb.
* `wc_jump_back_500` - From wall climb, jump back to flat surface.
* `wc_jump_back_down_AAA` - From wall climb, jump down to flat surface.
* `wc_jump_back_down_AAA_for_chain` - Untested
* `wc_jump_left_down_250` - From wall climb, jump down to the left, to flat surface.
* `wc_jump_right_down_250` - From wall climb, jump down to the right, to flat surface.

### `wallclimbdown`
* `wcd_climb_down45_250_wcd` - Untested
* `wcd_climb_down_250_wcd` - Wall climb straight down. Chain multiple of these together for continuous climbing downwards.
* `wcd_hang_down_drop_750` - Downwards wall climb into hanging on wall, then dropping down.
* `wcd_jump_down_250` - Downward wall climb into a jump down.

### `poleclimb`
* `pc_climb_250_pc` - Climbing straight up the pole. Chain multiple of these together for continuous pole climbing.
* `pc_climb_250_rotate_90_left_pc` - Climbing up the pole, but gradually rotate 90° clockwise.
* `pc_climb_250_rotate_90_leftb_pc` - Untested
* `pc_climb_250_rotate_90_right_pc`- Climbing up the pole, but gradually rotate 90° counter-clockwise.
* `pc_climb_250_rotate_90_rightb_pc` - Untested
* `pc_climb_250b_pc` - Untested
* `pc_climb_streetlight_left_to_pch` - Untested
* `pc_climb_streetlight_right_to_pch` - Untested
* `pc_into_pl` - Untested
* `pc_into_pr` - Untested
* `pc_jump_back_500` - From pole climb, jump back to flat surface.
* `pc_jump_back_500_down_375` - From pole climb, jump back and down to flat surface.
* `pc_jump_back_500_to_wc` - From pole climb, jump back into a wall, to a wall climb.
* `pc_jump_back_down_500` - From pole climb, jump down to a flat surface.
* `pc_rotate_right_180_pc` - Untested

### `perch`
* Untested

## Arachnotron
Traversal chains placed on walls should have their coordinates grabbed while facing away from said surface. Traversal Chains placed on ceilings don't have this restriction.

### `ceiling_hangout`
* `floor_to_ceiling` - Jump from floor to ceiling.
* `ceiling_to_floor` - Jump from ceiling to the floor.
* `ceiling_to_wall_center` - Jump from ceiling to a wall in front.
* `ceiling_to_wall_left` - Jump from ceiling to a wall on the left.
* `ceiling_to_wall_right` - Jump from ceiling to a wall on the right.

### `wall_hangout`
* `floor_to_wall` - Ignore
* `wall_to_ceiling` - Ignore
* `wall_to_floor` - Ignore
* `custom_wall_left_to_ceiling_90` - From a wall on the left, jump to the ceiling.
* `custom_wall_center_to_ceiling_90` - From a wall in front, jump to the ceiling.
* `custom_wall_right_to_ceiling_90` - From a wall on the right, jump to the ceiling.
* `custom_wall_left_to_floor_90` - From a wall on the left, jump to the floor.
* `custom_wall_center_to_floor_90` - From a wall in front, jump to the floor.
* `custom_wall_right_to_floor_90` - From a wall on the right, jump to the floor.
* `custom_floor_to_wall_left_90` - From the floor, jump to a wall on the left.
* `custom_floor_to_wall_center_90` - From the floor, jump to a wall in front.
* `custom_floor_to_wall_right_90` - From the floor, jump to a wall on the right.

Animations with the prefix `custom_`, need a modified animWeb decl to work. The vanilla `wall_hangout` subWebs having multiple animations, using scalars to determine the directional animation to use. I don't know of a way to specify scalars at this time.
