# SNIL Syntax Rules

## What are Syntax Rules?

Syntax rules are like grammar rules for SNIL code. They tell you how to write commands correctly so the computer understands what you want it to do. Following these rules makes sure your dialogue works properly.

## Basic Structure of SNIL Files

Every SNIL file should follow this basic structure:

```
name: DialogueName
Start
[your dialogue commands go here]
End
```

## Key Syntax Rules

### 1. Case Sensitivity
- SNIL commands are NOT case-sensitive
- `Start`, `start`, and `START` all work the same
- But be consistent to keep your code readable

### 2. Commands and Spaces
- Use spaces between different parts of commands
- Correct: `Nagatoro says Hello there!`
- Wrong: `Nagatoro saysHello there!`

### 3. Names with Spaces
- If a character or background name has spaces, keep them
- Example: `Player Name says Hi!`

### 4. Comments
- Use `#` or `//` to add comments that the computer ignores
- Comments help you remember what your code does
```
# This is a comment
name: MyDialogue
Start
Nagatoro says Hello! // This is also a comment
End
```

### 5. Quotes for Text with Special Characters
- Usually you don't need quotes around text
- But if your text has special characters, you might need quotes
- Example: `Nagatoro says "What's up?"`

### 6. Multiple Dialogues in One File
- Use `---` to separate different dialogues in the same file
```
name: FirstDialogue
Start
Nagatoro says Hello!
Jump To SecondDialogue

---

name: SecondDialogue
Start
Player says Hi back!
End
```

### 7. Function Structure
```
function {function_name}
[commands here]
end
```

### 8. If Statement Structure
```
IF {condition}
[commands when true]
else
[commands when false]
endif
```

### 9. If Show Variant Structure
```
If Show Variant
Variants:
[Option A]
[Option B]
True:
[commands when player chooses]
End
False:
[commands when player doesn't choose]
End
endif
```

## Common Mistakes to Avoid

1. **Forgetting End statements** - Every dialogue needs an `End`
2. **Wrong capitalization in names** - Make sure character names match exactly
3. **Missing spaces** - Always have spaces between command parts
4. **Forgetting function end** - Functions need `end` to close them
5. **Unclosed If statements** - Always end with `endif`
6. **Unclosed If Show Variant** - Always end with `endif`

## Tips for Writing Good SNIL Code

1. **Be consistent** - Use the same style throughout your code
2. **Use clear names** - Name your dialogues and functions so you know what they do
3. **Add comments** - Explain complex parts of your code
4. **Test often** - Run your code to make sure it works as expected
5. **Keep it organized** - Group related commands together
6. **Use proper indentation** - Makes code easier to read (though not required)

## Example of Good Syntax

```
# This is a simple greeting dialogue
name: Greeting
Start
Nagatoro says Hello there!
Player says Hi Nagatoro!
Wait 2 seconds

# Use a function for common greetings
function friendlyReply
Nagatoro says Nice to meet you!
Player says You too!
end

call friendlyReply
Nagatoro says See you later!
End
```