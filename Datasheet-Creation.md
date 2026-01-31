The creation of data sheet is so far the only confusing thing in this software. Datasheets are stored in a .json format in the `/home/luca/.config/warhammer-gadget/datasheets/` directory. Datasheets should adhere to the following format with the different sections duplicated and deleted as necessary.

```
{
    "unit_name": "name",
    "stats": {
        "movement": 0,
        "toughness": 0,
        "wounds": 0,
        "leadership": 0,
        "save": 0,
        "objective_control": 0,
        "invulnerable_save": "none"
    },
    "weapons": {
        "ranged": {
            "ranged_1": {
                "name": "name",
                "range": 0,
                "attacks": 0,
                "ballistic_skill": 0,
                "strength": 0,
                "type": "type",
                "ap": -0,
                "damage": 0
            },
            "ranged_2": {
                "name": "name",
                "range": 0,
                "attacks": 0,
                "ballistic_skill": 0,
                "strength": 0,
                "type": "type",
                "ap": -0,
                "damage": 0
            },
            "ranged_3": {
                "name": "name",
                "range": 0,
                "attacks": 0,
                "ballistic_skill": 0,
                "strength": 0,
                "type": "type",
                "ap": -0,
                "damage": 0
            }
        },
        "melee": {
            "melee_1": {
                "name": "name",
                "attacks": 0,
                "weapon_skill": 0,
                "strength": 0,
                "type": "type",
                "ap": -0,
                "damage": 0
            },
            "melee_2": {
                "name": "name",
                "attacks": 0,
                "weapon_skill": 0,
                "strength": 0,
                "type": "type",
                "ap": -0,
                "damage": 0
            }
        }
    },
    "abilities": {
        "core": {
            "name": "name"
        },
        "faction": {
            "name": "name"
        },
        "datasheet": {
            "datasheet_ability_1": {
                "name": "name",
                "description": "description"
            },
            "datasheet_ability_2": {
                "name": "name",
                "description": "description"
            }
        },
        "wargear": {
            "wargear_1":{
                "name": "name",
                "description": "description"
            },
            "wargear_2":{
                "name": "name",
                "description": "description"
            }
        }
    },
    "wargear_options": [
        "wargear option 1",
        "wargear option 2",
        "wargear option 3",
        "wargear option 4"
    ],
    "unit_composition": [
        "Unit leader line",
        "Unit size line",
        "Default unit loadout",
        "Point cost line 1",
        "Point cost line 2",
        "Base Size: Base Size"
    ],
    "keywords": {
        "keywords":[
        "keywords",
        "keywords",
        "keywords",
        "keywords",
        "keywords",
        "keywords"
        ],
        "faction_keywords": "faction keywords"
    },
    "lore": "lore text"
}

```

***

Copy the necessary info from your codex or data cards into the corresponding field and place in the datasheet folder.
This template is also in the repo under `datasheet_template`.   


***

# Explanation of values
> Note that all of the values are displayed here are purely random and any resemblance they have to any of the actually rules is purely coincidental 
### **`"unit_name"`**
This is the name of the unit according to the datasheet
> i.e. `"unit_name": "some_unit"`

## **`"stats"`**
This contains the following keys and values: `"movement"`, `"toughness"`, `"wounds"`, `"leadership"`, `"save"`, `"objective_control"`, `"invulnerable_save"`.
These are all integer values except for `"invulnerable_save"` which can be both a integer or a string saying `"none"` if the unit doesn't possess a invulnerable save. `movement` is provided without the inches symbol (") and `save` and `leadership` are provided without being appended with a plus (+).
> i.e. `"stats": {"movement": 10, toughness": 2, "wounds": 4, "leadership": 10, "save": 6, "objective_control": 1, "invulnerable_save": "none"}`.
> Or if they have a invulnerable save `"stats": {"movement": 10, toughness": 2, "wounds": 4, "leadership": 10, "save": 6, "objective_control": 1, "invulnerable_save": 5}`.

## **`"weapons"`**
This is block is split further into `"ranged"` and `"melee"`. With in each of these are multiple arrays the first of which being `"ranged_1"` and `"melee_1"` respectively. These blocks are named in the following format with N being the Nth weapon on the datasheet `"ranged_N"` and `"melee_N"` respectively.

### `"ranged"`
This block is, like said above, split into `"ranged_N"` arrays within these arrays are the following keys and values:
```
"ranged": {
            "ranged_1": {
                "name": "name",
                "range": 0,
                "attacks": 0,
                "ballistic_skill": 0,
                "strength": 0,
                "type": ["Ranged", "type"],
                "ap": 0,
                "damage": 0
            }
```
Please note that ballistic skill and AP(armour piercing) are provided without `+` and `-` respectively. If the weapon has a ability that means that it automatically hits (e.g. torrent) then you would add the name of the ability to the `"type"` object and change `"ballistic_skill"` to `null`. If the weapon does not have any abilities then `type` should be as following `"type": ["Ranged"]`.

### `"melee"`
This block, like the ranged block, is split into `"melee_N"` arrays. The format is very similar to the `"ranged"` block:
```
"melee": {
            "melee_1": {
                "name": "name",
                "attacks": 0,
                "weapon_skill": 0,
                "strength": 0,
                "type": ["Melee", "type"],
                "ap": 0,
                "damage": 0
            }
```
The same rules about the `"ranged"` block applies to this block as well, except change `"ballistic_skill"` to `"weapon_skill"`.