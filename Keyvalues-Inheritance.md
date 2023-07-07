## Basics
Entity page is generated based on entityname.json and it's base classes (these can be seen in FGD). 
Most entities uses BaseClasses to pick keyvalues shared between many entities. Let's see env_blood for example:

```
@PointClass base(Targetname, Angles) size(-8 -8 -8, 8 8 8) color(210 0 0)
 = env_blood : "Blood Effects"
```

It's using Targetname and Angles as base classes, so let's inspect these:

```
@BaseClass base(Mandatory) = Targetname
[
	targetname(target_source) : "Name"
]

@BaseClass = Angles
[
	angles(string) : "Pitch Yaw Roll (X Y Z)" : "0 0 0"
]
```

As you can see Targetname have another base class called Mandatory, let's see it as well:

```
@BaseClass = Mandatory
[
	ondestroyfn(string) : "OnDestroy Function"
]
```

All these entries are used to "describe" env_blood.
Final entity page will be generated from combination of three files:
* BaseClasses/Mandatory.json
* BaseClasses/Targetname.json
* BaseClasses/Angles.json
* Entities/env_blood.json

Final webpage will display content in specific order:
1. Entity Name (from FGD)
2. Entity Description (from env_blood.json)
3. All keyvalues from Mandatory.json
4. All keyvalues from Targetname.json
5. All keyvalues from Angles.json
6. All keyvalues from env_blood.json
7. Combination of spawnflags from Targetname, Angles and env_blood
8. Notes
9. Issues

So base classes keyvalues comes first, starting from top most for each, and then entity keyvalues (same rule is used by Hammer Editor).
Only exceptions are "spawnflags", they will be always displayed and bottom of the website, above notes and issues.

## Overrides
You know now that keyvalues are picked in order, in env_blood it's Mandatory->Targetname->Angles->env_blood
But what if Target.json and enb_blood.json have same keyvalue documented? Generator handles this with Keyvalue Description Override.

If you check [env_blood](https://www.svenmanor.com/entity-guide/env_blood) you'll see that it uses "targetname" description from env_blood.json, not Targetname.json. That is because env_blood overrides Targetname.

## Traversing class tree

For env_blood the exact process in which files are traversed is following:
* Check if env_blood have BaseClasses in FGD
* Found two base classes: Targetname and Angles
* Check if Targetname have BaseClasses in FGD
* Found one base class: Mandatory
* Check if Mandatory have BaseClasses in FGD
* Mandatory have no base classes so get it's keyvalues from FGD and write descriptions from BaseClasses/Mandatory.json
* Return from Mandatory to Targetname
* Targetname has no more base classes -> Get it's keyvalues from FGD and write descriptions from BaseClasses/Targetname.json
* Return from Targetname to env_blood
* env_blood have one more base class: Angles
* Check if Angles have BaseClasses in FGD
* Angles have no base classes so get it's keyvalues from FGD and write descriptions from BaseClasses/Angles.json
* Return from Angles to env_blood
* env_blood has no more base classes -> Get it's keyvalues from FGD and write descriptions from Entities/env_blood.json
* duplicated entry targetname (env_blood and Targetname), replacing targetname description from Targetname with targetname description in env_blood.

This process may be complicated at first, and it may not be need to learning how it's work exactly, but it's good to know how keyvalues are overriden in case there is some problem with wrong description beign displayed on entity webpage.
