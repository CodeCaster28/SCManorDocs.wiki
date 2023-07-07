Example .json file with general explenations:
```
{
  "Classname": "entity_class",
  "Description": "Here is the entity description that is displayed on top of page. Every entity should have description.",
  "KeyDescriptions": [
    {
      "keyName": "keynameX",
      "keyDescription": "Key X description",
      "keyChoices": []
    },
    {
      "keyName": "keynameY",
      "keyDescription": "Key Y description",
      "keyChoices": []
    },
    {
      "keyName": "keynameWithChoices",
      "keyDescription": "Key with multiple choices description. These reflects 'choices' key type from FGD. They can be empty if they are too obvious to describe (any of them ar all of them, just leave empty quotes) but choice value must be exactly the same as in FGD.",
      "keyChoices": [
        {
          "choiceValue": "0 ",
          "choiceDescription": "Choice 0 description."
        },
        {
          "choiceValue": "1 ",
          "choiceDescription": "Choice 1 description."
        },
        {
          "choiceValue": "2 ",
          "choiceDescription": ""
        }
      ]
    },
	{
      "keyName": "spawnflags",
      "keyDescription": "Spawnflags are formatted as keyvalue in .json, but it will automatically be placed inside separated section in Entity documentation.",
      "keyChoices": [
        {
          "choiceValue": "1",
          "choiceDescription": "Here goes flag #1 description."
        },
		{
          "choiceValue": "2",
          "choiceDescription": "Please make sure choiceValue for flags are the same as in FGD."
        },
		{
          "choiceValue": "32",
          "choiceDescription": "Like here- flags 4, 8 and 16 are skipped in FGD but 32 is present."
        },
		{
          "choiceValue": "64",
          "choiceDescription": "Always put flags in incremental order."
        }
      ]
    }
  ],
  "Notes": [
    "Notes goes here.",
	"Each line is isseparated 'info' that provides mapper with some tips or additional informations about this entity and it's keyvalues."
  ],
  "Issues": [
    "Known issues goes here.",
    "This can be everything from telling that something is not working properly to practices that should be avoided when working with this entity.",
    "Each line is a separate issue."
  ]
}
```

## Media file

Some entities can have sounds previews added inside keyvalue choices. These are pointing to files hosted on svenmanor.com:

```
{
      "keyName": "stopsnd",
      "keyDescription": "Sound which is played once as the {{ entname }} stops moving.",
      "keyChoices": [
        {
          "choiceValue": "0",
          "choiceDescription": ""
        },
        {
          "choiceValue": "1",
          "choiceDescription": "",
		  "media": "../audio/servo-sliding-stop.wav?controlsList=nodownload-nofullscreen-noremoteplayback"
        },
        {
          "choiceValue": "2",
          "choiceDescription": "",
		  "media": "../audio/pneumatic-sliding-stop.wav?controlsList=nodownload-nofullscreen-noremoteplayback"
        },
(...)
```

## Markdown
Please check this example of "Trigger" base class:

```
      "keyName": "master",
      "keyDescription": "Name of the [multisource](../multisource) entity that (temporary) disables this {{ entname }}. (...)
```

### Link to other pages
You can use ``[text](../path)`` to link to other page within website. In example above, "multisource" text will be turned into link. Considering we're in entity-guide/func_door, clikcing on this link will send you to entity-guide/multisource.

### Displaying name of current entity
Use ``{{ entname }}`` in base classes to replace it with current entity name. 

Keyvalue from example above will look like this in func_door page:
``Master master : Name of the multisource entity that (temporary) locks this func_door.``

It will look like this in trigger_once:
``Master master : Name of the multisource entity that (temporary) locks this trigger_once.``

### Other info
* BaseClasses do not need to have "Description" set. It's not used anywhere.
* Spawnflags do not need to have "keyDescription" set. It's also not used anywhere.
* Notes and issues sections are optional.
