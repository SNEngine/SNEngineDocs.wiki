The SNIL Editor provides comprehensive syntax highlighting to make your scripts more readable and easier to work with.

## Color Scheme

The editor uses a carefully designed color scheme for different elements:

### Comments
- **Color**: Green (`#608B4E`)
- **Style**: Used for `#` and `//` comments
- **Purpose**: Distinguish explanatory text from executable code

### Directives
- **Color**: Blue (`#61AFEF`)
- **Style**: Bold
- **Elements**: `name:`, `Start`, `End`
- **Purpose**: Highlight structural elements of SNIL scripts

### Keywords and Commands
- **Color**: Orange (`#FFB86C`)
- **Style**: Bold
- **Elements**: Command keywords like `Show Background`, `Wait`, `Clear Background`
- **Purpose**: Make important commands stand out

### Functions
- **Color**: Cyan (`#56B6C2`)
- **Style**: Bold
- **Elements**: `function`, `call`, `end` for function definitions
- **Purpose**: Distinguish reusable code blocks

### Dialogue Text
- **Color**: Light Gray (`#ABB2BF`)
- **Style**: Regular
- **Elements**: Text following the `says` command
- **Purpose**: Make dialogue content readable

### Parameters
- **Color**: Gold (`#FFD700`)
- **Style**: Bold
- **Elements**: Template parameters in curly braces `{}`
- **Elements**: Character names in dialogue lines
- **Purpose**: Highlight variable elements and character names

### Default Text
- **Color**: White (`#FFFFFF`)
- **Style**: Regular
- **Elements**: General text that doesn't match other categories
- **Purpose**: Base color for unclassified content

## Smart Parameter Highlighting

The editor includes smart parameter highlighting that matches actual usage against defined patterns from `snil_syntax.json` and highlights corresponding arguments based on the syntax patterns.

For example, in a line like `Wait 2 seconds`, the number `2` will be highlighted as a parameter since it matches the pattern `Wait {seconds} seconds` from the syntax definition.

## Template Parameter Support

The editor properly highlights template parameters (content within curly braces `{}`) based on the syntax patterns defined in the `snil_syntax.json` file, making it easy to identify variable placeholders in your scripts.