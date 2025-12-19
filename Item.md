# Intro

Item config files are located at:
`/assets/item_data/<category_folder>/<filename>.cfg`

# Template
```
id="item_ID"
value=0
primary_interaction=0
secondary_interaction=0
base_size=1
base_weight=1.0
category=0
equipment_slot=0
is_pickable=true
is_usable=true
is_stackable=true
can_be_hanged=true
uses=1
use_weight=0.1
health_recovery=0
stamina_recovery=0
capacity=10
item_weight_multiplier=1.0
is_hard=false
```

# Explanation
- **id** - string identifying this item in the database. [Mandatory, String]
- **value** - monetary value of an item. [Mandatory, Integer]
- **primary_interaction** - action activated when pressing the primary interaction key bind. [Mandatory, Integer]
- **secondary_interaction** - action activated when pressing the secondary interaction key bind. [Mandatory, Integer]
- **base_size** - base size of an item, used for container capacity calculations. [Mandatory, Integer]
- **base_weight** - base weight of an item in kilograms, used for container weight and player carry weight calculations. [Mandatory, Float]
- **category** - item category, used for sorting of item lists (container contents, shop listings). [Mandatory, Integer]
- **equipment_slot** - equipment slot item can be put in. [Mandatory, Integer]
- **is_pickable** - can the item be picked. [Mandatory, Boolean]
- **is_usable** - can the item be used. [Mandatory, Boolean]
- **is_stackable** - can the item be stacked inside a container or should it be split into individual entries. [Mandatory, Boolean]
- **can_be_hanged** - can the item be hanged on a wall. [Optional, Boolean]
- **uses** - how many time can this item be used before disappearing. [Optional, Integer]
- **use_weight** - weight (in kilograms) added to the base weight for each dose of the item left. [Optional, Float]
- **health_recovery** - amount of health restored with each use. Used only for consumables. [Optional, Float]
- **stamina_recovery** - amount of stamina restored with each use. Used only for consumables. [Optional, Float]
- **capacity** - max capacity of items stored inside a container. Used only for containers. [Optional, Integer]
- **item_weight_multiplier** - Multiplier applied to the weight of items stored inside the container. Used only for containers. [Optional, Float]
- **is_hard** - whether container is hard or soft. Hard containers keep their size regardless of their contents, while soft containers change their size depending on what's inside. Used only for containers (conceptual type, like a box or clothing with pockets, not category parameter). [Optional, Boolean]

# Special Parameters
Some parameters refer to project specific indexes and as a result are limited to pre-defined value options. Any values outside of these limited options can cause unexpected issues so make sure to double check when setting them up.

## Primary/secondary Interaction
```
primary_interaction=0
secondary_interaction=0
```

| Value | Action |
|-|-|
| 0 | Pick up (into container if equipped and has enough space, hands otherwise) |
| 1 | Equip (will replace item in slot if necessary) |
| 2 | Use |
| 3 | Open (container) |
| 4 | None |

## Category
```
category=0
```

| Value | Category |
|-|-|
| 0 | Aid |
| 1 | Clothes |
| 2 | Consumable |
| 3 | Containers |
| 4 | Guns |
| 5 | Keys |
| 6 | Melee |
| 7 | Misc |
| 8 | Readable |
| 9 | Tools |

## Equipment Slot
```
equipment_slot=6
```

|Value|Slot|
|-|-|
| 0 | Item (belt like attachment point) |
| 1 | Head |
| 2 | Torso |
| 3 | Legs |
| 4 | Feet |
| 5 | Backpack |
| 6 | Selected |