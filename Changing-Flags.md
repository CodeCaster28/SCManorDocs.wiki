# Changing Flags

```
    {
      "keyName": "spawnflags",
      "keyDescription": "SpawnflagsEmpty",
      "keyChoices": [
        {
          "choiceValue": "1 ",
          "choiceDescription": "Causes the beam to be activated from map load onwards. Only makes sense in combination with the 'Toggle'-flag below."
        },
        {
          "choiceValue": "2 ",
          "choiceDescription": "Causes the env_beam entity to be toggleable instead of causing just one temporary beam when triggered."
        },
        {
          "choiceValue": "4 ",
          "choiceDescription": " If the 'Toggle'-flag is set along with this, this causes the env_beam's delay till striking again to be a random number between zero and the 'Strike again time'-value you specified."
        },
        {
          "choiceValue": "8 ",
          "choiceDescription": "Set it to form a circled beam which uses start and end point as the ring's intersection points, with the ring's center being in the middle between them. This requires start and end entity to be brush entities. Use of two func_trains with origin brushes is encouraged, as that is seen in the Half-Life single player! The ring always aligns itself to lie on the horizon of either of the two points looking at the other in respect to the z-axis."
        },
        {
          "choiceValue": "16",
          "choiceDescription": "If set, sparks will be emitted at the start entity."
        },
        {
          "choiceValue": "32",
          "choiceDescription": "If set, sparks will be emitted at the end entity."
        },
        {
          "choiceValue": "64",
          "choiceDescription": "If set, a bullet hole decal will be created whenever the beam hits a surface."
        },
        {
          "choiceValue": "128",
          "choiceDescription": "If set, the beam will fade invisible towards the start point."
        },
        {
          "choiceValue": "256",
          "choiceDescription": "If set, the beam will fade invisible towards the end point."
        }
      ]
    }
```