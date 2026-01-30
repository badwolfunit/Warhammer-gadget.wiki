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
        "Default unit loudout",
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

## Explanation of values

### **`"unit_name"`**
This is the name of the unit according to the datasheet
> i.e. `"unit_name": "some_unit"`

### **`"stats"`**
This contains the following keys and values: `"movement"`, `"toughness"`, `"wounds"`, `"leadership"`, `"save"`, `"objective_control"`, `"invulnerable_save"`.
These are all integer values except for `"invulnerable_save"` which can be both a integer or a string saying `"none"` if the unit doesn't possess a invulnerable save. `movement` is provided without the inches symbol (") and `save`, `"invulnerable` and `leadership` are provided without being appended with a plus (+).
> i.e. `"stats": {"movement": 10, toughness": 2, "wounds": 4, "leadership": 10, "save": 6, "objective_control": 1, "invulnerable_save": "none"}`.
> Or if they have a invulnerable save `"stats": {"movement": 10, toughness": 2, "wounds": 4, "leadership": 10, "save": 6, "objective_control": 1, "invulnerable_save": 5}`.
