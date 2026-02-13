<a name="(TOP)"></a>
The creation of data sheet is so far the only confusing thing in this software. Datasheets are stored in a .json format in the `/home/luca/.config/warhammer-gadget/datasheets/` directory. Datasheets should adhere to the following format with the different sections duplicated and deleted as necessary.
Please note that the layout of the template is inspired by the layout provided on the Warhammer 40,000 app.

# Example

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
# File naming
This is not necessary however for ease of use it is ideal to name the datasheet files something along these lines:
* A. `faction_name_unit_name`
* B. `unit_name`
As this is python snake_case is preferred however feel free to use camelCase, kerbab-case, dot.notation or anyother form of writing that doesnt use whitespace. (use-Camel-Kerbab-Case-If-You-Want-It-To-It-Sounds-Like-Something-That-You-Would-Never-Want-To-Eat)

# Explanation of values
> Note that all of the values are displayed here are purely random and any resemblance they have to any of the actually rules is purely coincidental 
## **`"unit_name"`**
This is the name of the unit according to the datasheet
i.e. `"unit_name": "some_unit"`

## **`"stats"`**
This contains the following keys and values: `"movement"`, `"toughness"`, `"wounds"`, `"leadership"`, `"save"`, `"objective_control"`, `"invulnerable_save"`.
These are all integer values except for `"invulnerable_save"` which can be both a integer or a `null` value if the unit doesn't possess a invulnerable save. `movement` is provided without the inches symbol (") and `save`, `invulnerable_save` and `leadership` are provided without being appended with a plus (+). Example:
```"stats": {
    "movement": 10,
    "toughness": 2,
    "wounds": 4,
    "leadership": 10,
    "save": 6,
    "objective_control": 1,
    "invulnerable_save": null
}
```
Or if they have a invulnerable save:
```
"stats": {
    "movement": 10,
    "toughness": 2,
    "wounds": 4,
    "leadership": 10,
    "save": 6,
    "objective_control": 1,
    "invulnerable_save": 5
}
```

## **`"weapons"`**
This block is split further into `"ranged"` and `"melee"`. With in each of these are multiple arrays the first of which being `"ranged_1"` and `"melee_1"` respectively. These blocks are named in the following format with N being the Nth weapon on the datasheet `"ranged_N"` and `"melee_N"` respectively. Copy the code blocks to add as many weapons as you need. Please note that the order of the weapons does not matter and even with one weapon of that type you must use the "ranged_N"/"melee_N" naming system.
Note:
Even if the unit (for some reason) has no ranged or melee weapons remove `"ranged"` and `"melee"` however leave `"weapons"`. If not a error will be caused and it will not be able to show any more of the datasheet.

### `"ranged"`
This block is, like said above, split into `"ranged_N"` arrays within these arrays are the following keys and values:
```
"ranged": {
            "ranged_1": {
                "name": "some_weapon",
                "range": 72,
                "attacks": 3,
                "ballistic_skill": 0,
                "strength": 0,
                "type": ["Ranged", "type"],
                "ap": 0,
                "damage": 0
            }
```
Please note that ballistic skill and AP(armour piercing) are provided without `+` and `-` respectively and range is provided without the inches symbol ("). If the weapon has a ability that means that it automatically hits (e.g. torrent) then you would add the name of the ability to the `"type"` object and change `"ballistic_skill"` to `null`. If the weapon does not have any abilities then `type` should be as following `"type": ["Ranged"]`.
Note:
If the unit does not have any ranged weapons delete the ranged section.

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
Note:
If the unit does not have any melee weapons delete this block.

## **`"abilities"`**

This is split into 4 smaller code blocks: `"core"`, `"faction"`, `"datasheet"` and `"wargear"`. The final two are yet again split into `"datasheet_N"` and `"wargear_N"` with N being the number of the ability beginning with 1. Please note that the order of the abilities does not matter and even with one ability you must use the `"datasheet_N"`/`"wargear_N"` naming system. This code block follows the format bellow:
```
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
    }
```
Note:
If the unit does not have a core or wargear ability simply delete the corresponding block
## **`"wargear_options"`**
This is stored as an object. Each wargear option is a new string within the object. Example:
```
"wargear_options": [
        "This model can have this weapon replaced with this weapon",
        "1 model per 5 models in this unit can have this weapon replaced with this weapon",
        "1 model in this unit can have this special wargear equipped"
    ]
```
Note:
This block can be deleted if not applicable to the unit's datasheet
## **`"unit_composition"`**
The block of code for unit composition is done similarly to `"wargear_options"`. Example:
```
"unit_composition": [
        "1 unit leader",
        "4-19 other models",
        "Each model is equipped with: some ranged weapon, some melee weapon",
        "1 unit leader + 4-9 other models = 143 points",
        "1 unit leader + 10-19 other models = 286",
        "Base Size: 32mm"
    ]
```
Notes: 
Base size is optional.

## **`"transport"`**
**This block is for transport units only**
This is a basic string containing rules on how many and which models can embark on the transport. Example:
```
"transport": "This model  has a transport capacity 14 infantry models"
```
Note:
This block can be deleted if not applicable to the unit's datasheet

## **`"damaged"`**
This block is comprised of two sections: `"damaged_range"` and `"damaged_rule"`. `"damaged_range"` is the range said on the datasheet (e.g. 1-5 wounds remaining). `"damaged_rule"` describes the debuff applied to the unit when it is within the damaged range. Example:
```
"damaged": {
        "damaged_range": "1-5 wounds remaining",
        "damaged_rule": "When this unit has 1-5 wounds remaining, apply this debuff"
}
```
Note:
This block can be deleted if not applicable to the unit's datasheet

## **`"leader"**
This designates whether the unit is a leader. It can be set a string saying what units it can lead or if the model isn't a leader it can either be set to null or omitted entirely. Example
If the model is a leader:
```
"leader": "This model can be attached to the following units: Some unit"
```
or if the model isn't a leader:
```
"leader": false
```
or `"leader"` is omitted entirely.

## **`"keywords"`**
This is for the keywords listed at the bottom of a datasheet. It is split into two section `"keywords"` and `"faction_keywords"`. These are both shown at the bottom of the datasheet which you are copying the rules out off. Example:
```
"keywords": {
        "keywords":[
        "keywords",
        "keywords",
        "keywords",
        "keywords",
        "keywords",
        "keywords"
        ],
        "faction_keywords": "faction keyword"
    }
```

## **`"lore"`**
This is the chunk of backstory shown at the top of your codex datasheets. It is stored as a simple key and value pair with the value as a string. Example:
```
"lore": "lore text"
```
Note:
This is optional as it does not affect gameplay.

# **IF YOU HAVE ANY OTHER QUESTIONS ASK ME VIA ISSUES OR EMAIL ME AT [Badwolfunit@icloud.com](mailto:Badwolfunit@icloud.com)**
## *Also if you need help making a datasheet you can email me*