All flags are treaded as "spawnflags" keyvalue with keychoices. Just change/add choice value with corresponding flag value and change it's description:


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
        }
      ]
    }
```