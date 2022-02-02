# General Information

## Entity Number/Name
The Traversal Info tab requires you to enter a number of the entity. This number is padded to 6 decimal places, and appended to the entity name. For example, creating traversal info for an Imp with the entity number 13, generate an entity named `mod_info_traversal_000013_imp`. This number is automatically incremented by 1 after each entity generated. If no number is given, then it will be automatically set to 0. Since `idTraversalInfo` are small self contained entities, that are generated in bulk (sometimes in the hundreds, if not a thousand, when accounting for all demons types + reciprocal traversals), an incrementing number is the easiest way to uniquely name them.

The other tabs require you to enter a name for the entity, instead of a number. This string is appended to the entity name, followed by the demon type if applicable, and an incrementing letter for every subsequent entity. For example, creating two `idInfoPath` with the name "wowee_full_auto" gives you `mod_info_path_wowee_full_auto_a` and `mod_info_path_wowee_full_auto_b`. Since these entities are not going to be generated in such large quantities, and are likely used for more specific situations, giving the entity a proper name is a better way to distinguish them from each other. Additionally, these entities are often chained together, so an incrementing letter helps to differentiate each entity in the chain (though in hindsight, this limits the quantity of entities in a chain to 26).

## Inputting Coordinates
Coordinates are entered in the format `x y z`, and in the case of the Dedicated Traversal Chain tab, `x y z yaw`. The intended use is for you to stand where you want an entity to be, enter `where` in the console (or have it bound to a key), and then paste into the coordinate field in question. The program assumes you are using the default `pm_NormalViewHeight` value of 1.65735, and automatically subtracts it from your z-values when making entities. At the time of writing, this value is hardcoded and can't be changed in a config file, like you could with the old Py version.


## Monster Type Selection
Not much to say. At least one monster type needs to be selected, for the first two tabs anyways, in order to make an entity. You can pick individual demons, or select a preset. Using a preset ignores any of the individual selections made. Note that all of the Misc. demons are excluded from every preset.


