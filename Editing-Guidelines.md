## General rules
Please follow these guidlines when editing entity guide documentation:
* Start entries with capital letters and insert periods at the end of a sentences.
* Try to refer to other keyvalues and flags with double quotes (with escape char), and for choices with single quotes, e.g.
```With \"Toggle\" flag enabled the behaviour is based on trigger use-type: 'On'- move forward, 'Off'- move backward, 'Toggle'- move.```
* Use {{ entname }} and links to other pages [[more info](https://github.com/CodeCaster28/SCManorDocs/wiki/Entity-.json-File-Structure)]

## Targetname
When describing targetname, try to use structure similar to other entities:

```
Set name of env_fade so other entities can trigger it to start fade effect. Every trigger use-type works uniformly. Triggering fade that is in progress restarts fade. Can be kill-targeted but fade effect will play to it's end.",
```

Start with "Set name of {{ entname }} so other entities can trigger it to <here place what happens after triggered>"

Take into account use-type this entity receives.

If it behaves the same no matter if it's on, off or toggle: "Every trigger use-type works uniformly."

If it differs based on use-type: "Depending on trigger use-type: 'On'- enable monster, 'Off'- disable monster, 'Toggle'- toggles monster."

Add some helpful info if needed e.g. "Triggering fade that is in progress restarts fade."

Write if entity can be kill-targeted (most of entities can), and some info if killtargetting does not remove all of entity effects: "Can be kill-targeted but fade effect will play to it's end."

Other examples:

func_door:

```
"keyDescription": "Set name of {{ entname }} so other entities can trigger it to open or close it. Behaviour, when triggered, depends on \"Obey Trigger Mode\" value. See \"Obey Trigger Mode\" for more details on how door behaves depending on selected mode. Can be kill-targeted.",
```

Monster (base class)

```
"keyDescription": "Set name of {{ entname }} so other entities can trigger it to activate or deactivate it. Works only with \"Start Inactive\" flag. Depending on trigger use-type: 'On'- enable monster, 'Off'- disable monster, 'Toggle'- toggles monster. Can be kill-targeted.",
```

ammo_buckshot

```
"keyDescription": "Set name of {{ entname }} so other entities can trigger it. Only 'On' and 'Toggle' trigger use-types are accepted which makes item be picked up by player '!activator'. Kill-targeting this entity will remove {{ entname }} and stop it from respawning.",
```

trigger_condition

```
"keyDescription": "Set name of {{ entname }} so other entities can trigger it to start monitoring keyvalue (or compare once when \"Cyclic\" flag is checked). With \"Cyclic\" flag disabled the behaviour is based on trigger use-type: 'On'- turn comparator on, 'Off'- turn comparator off, 'Toggle'- toggle comparator. With \"Cyclic\" flag enabled only \"On\" and \"Toggle\" trigger use-types are accepted to compare once. Can be kill-targeted.",
```

## Target
Similary, "target" keyvalues should follow single standard. You should describe conditions of triggering target:

```
"Entity to trigger when text is displayed. Trigger use-type is 'Toggle'."
```

Or of target is used for something else that triggering:

```
"Name of an op4mortar entity to control. If bad value specified, the game crashes.",
```

## Non functionals
Sometimes keyvalues are not doing anything in the game. They are usually a lefovers from Half-life or Quake. You can describe obsoletes in similar way that other entities:

```
"Non-functional in {{ entname }}."
```
