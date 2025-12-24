SNIL is a hybrid scripting language for narrative-driven games.  
It stands at the intersection of **classic procedural scripting**, **visual novel narration**, and **modern structured data styles**.

This document presents the full genealogy of SNIL with explanations and code examples from all three ancestor families.

---

## 1. JASS — The Logic Ancestor (Warcraft III)

SNIL inherits strict execution discipline, explicit control flow, and variable assignment syntax from JASS.

### JASS Example
~~~jass
function BeachActivity takes nothing returns nothing
    local integer playerScore = 0
    call ShowUnit(Nagatoro)
    call ClearBackground()
    set playerScore = 100
endfunction

call BeachActivity()
~~~

### SNIL Equivalent
~~~snil
call beachActivity

function beachActivity
set playerScore = 0
Show Nagatoro
Clear Background
set playerScore = 100
end
~~~

### Inherited Concepts
- Explicit `function / end` blocks
- Mandatory `call` keyword
- Variable declaration and assignment with `set` keyword
- Linear, deterministic execution
- Procedural mindset over implicit behavior

SNIL preserves this rigidity to ensure predictable gameplay logic.

---

## 2. Ren'Py — The Narrative Ancestor (Visual Novels)

From Ren'Py, SNIL borrows its human-readable storytelling syntax and scene orchestration.

### Ren'Py Example
~~~renpy
label beach_scene:
    scene bg beach
    show nagatoro happy
    n "Welcome to our story!"
    pause 2
    jump exploration
~~~

### SNIL Equivalent
~~~snil
name: BeachScene
Show Background Beach
Show Nagatoro with emotion Happy
Nagatoro says Welcome to our story!
Wait 2 seconds
Jump To Exploration
~~~

### Inherited Concepts
- Dialogue without string boilerplate  
- Scene-to-scene navigation via `Jump`  
- Visual commands as first-class statements  
- Explicit timing for dramatic pacing  

Narrative actions in SNIL are executable instructions, not decorative text.

---

## 3. JavaScript & YAML — The Structural Relatives

Modern languages influence SNIL’s organization, naming, and metadata design.

### YAML Example
~~~yaml
scene:
  name: OpeningScene
  background: classroom
  characters:
    - Nagatoro
    - Senpai
~~~

### JavaScript Example
~~~js
function teaConversation() {
    show("Nagatoro");
    say("Nagatoro", "Do you like tea?");
}
~~~

### SNIL Equivalent
~~~snil
function teaConversation
Show Nagatoro
Nagatoro says Do you like tea?
end
~~~

### Inherited Concepts
- Declarative metadata via `name:`  
- CamelCase function naming  
- Separation of structure and behavior  
- Readability over syntactic density  

SNIL blends declarative and procedural styles without becoming a full general-purpose language.

---

## 4. Native SNIL Conditional Logic (If / Else)

In addition to its inherited features, **SNIL defines its own narrative-first conditional system**, designed specifically for **player choice and interaction**.

### SNIL Conditional Syntax
~~~snil
If Show Variant
Variants:
[Option A]
[Option B]
[Option C]

True:
[Commands to run if player selects an option]

False:
[Commands to run if player doesn't select anything or cancels]
endif
~~~

### Example: Player Choice Branch
~~~snil
If Show Variant
Variants:
[Compliment Nagatoro]
[Tease Nagatoro]
[Stay Silent]

True:
Nagatoro says Huh? That was unexpected...
Increase Affection by 1
Jump To NextScene

False:
Nagatoro says ...
Wait 1 seconds
Jump To AwkwardSilence
endif
~~~

### Design Intent
- Conditionals are **choice-driven**, not purely logical  
- `True` represents **player commitment**  
- `False` represents with request variant on the GUI  
- Reads like narrative flow, executes like code  

This replaces traditional `if (condition) {}` syntax with a structure better suited for interactive storytelling.

---

## 🛠 Feature Comparison

| Feature | SNIL Example | Origin |
|------|-------------|--------|
| Logic wrapper | `function / end` | JASS |
| Execution | `call activity` | JASS |
| Variable assignment | `set variable = value` | JASS |
| Dialogue | `Character says ...` | Ren'Py |
| Scene navigation | `Jump To Scene` | Ren'Py |
| Timing | `Wait 2 seconds` | Ren'Py |
| Metadata | `name: SceneName` | YAML |
| Naming style | `camelCase` | JavaScript / C# |
| Choice conditionals | `If Show Variant` | SNIL (native) |

---

## Design Philosophy

SNIL makes game logic readable as prose while remaining executable and deterministic.

- Writers read scripts as stories  
- Developers reason about control flow  
- Designers modify scenes without touching engine code  

---

## One-Sentence Lineage

**JASS provides discipline → Ren'Py provides voice → YAML/JS provide structure → SNIL adds native choice logic → a narrative-first scripting language emerges.**
