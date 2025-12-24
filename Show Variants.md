# If Show Variant in SNIL

## What is If Show Variant?

If Show Variant is a special command in SNIL that lets you give players choices and run different code based on what they pick. It shows options on screen and then executes different commands depending on whether the player made a choice or not.

## If Show Variant Syntax

```
If Show Variant
Variants:
[Option A]
[Option B]
[Option C]
...
True:
[Commands to run if player selects an option]
False:
[Commands to run if player doesn't select anything/cancels]
endif
```

## Example

```
name: ShowVariantsExample
Start
Nagatoro says Select Variants
If Show Variant
Variants:
A
B
C
True:
Nagatoro says True branch
End
False:
Nagatoro says False branch
End
endif
```

## How It Works

1. The player sees all the variant options (A, B, C in the example)
2. If the player picks one of the options, the "True" section runs
3. If the player doesn't pick anything or cancels, the "False" section runs
4. The "True" section runs when a choice is made
5. The "False" section runs when no choice is made

## Tips for Using If Show Variant

1. Write clear, different options so players understand their choices
2. Make sure both "True" and "False" sections lead to a proper ending
3. Keep option text short but meaningful
4. Think about what should happen in both cases (when player chooses vs. doesn't choose)
5. Each section (True/False) needs its own "End" or "Jump To" command to finish properly