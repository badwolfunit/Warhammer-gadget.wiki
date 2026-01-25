The creation of data sheet is so far the only confusing thing in this software. Datasheets are stored in a .json format in the `/home/luca/.config/warhammer-gadget/datasheets/` directory. Datasheets should adhere to the the following format with the different sections duplicated and deleted as necessary.

```
 {
    "unit_name": "name",
    "stats": {
        "movement": 0,
        "strength": 0,
        "toughness": 0,
        "wounds": 0,
        "leadership": 0,
        "save": 0,
        "objective_control": 0
    },
    "weapons": {
        "ranged": [
            {
                "name": "name",
                "range": 0,
                "attacks": 0,
                "ballistic_skill": 0,
                "strength": 0,
                "type": "type",
                "ap": -0,
                "damage": 0
            },
            {
                "name": "name",
                "range": 0,
                "attacks": 0,
                "ballistic_skill": 0,
                "strength": 0,
                "type": "type",
                "ap": -0,
                "damage": 0
            },
            {
                "name": "name",
                "range": 0,
                "attacks": 0,
                "ballistic_skill": 0,
                "strength": 0,
                "type": "type",
                "ap": -0,
                "damage": 0
            }
        ],
        "melee": [
            {
                "name": "name",
                "attacks": 0,
                "weapon_skill": 0,
                "strength": 0,
                "ap": -0,
                "damage": 0
            },
            {
                "name": "name",
                "attacks": 0,
                "weapon_skill": 0,
                "strength": 0,
                "ap": -0,
                "damage": 0
            }
        ]
    },
    "abilities": {
        "faction": {
            "name": "name"
        },
        "datasheet": [
    {
      "name": "name",
      "description": "description"
    }
  ],
  "wargear": [
    {
      "name": "name",
      "description": "description"
    }
  ],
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
    }

```

Copy the necessary info from your codex or data cards into the corresponding field and place in the datasheet folder.
This template is also in the repo under `datasheet_template`.   