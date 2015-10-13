## Code Conventions

Follow the standard Google Java Style, found [here](https://google.github.io/styleguide/javaguide.html), with a single exception of indentation.  Default indentation (4 spaces) can be used instead of 2 spaces for each block.

Some highlights of the style:
* Braces are K&R style.  This means the opening brace is on the same line as the code beginning the block, and the closing brace is on its own line.
* Braces are always used, even if not required by the compiler.  Even if there is only a single line of code in the block, enclose it in braces.
* One statement per line.
* Column limit of 100 characters per line.  Line break the line if a statement exceeds this.  There are a few exceptions, which can be found in the style guide if necessary.
* One variable per declaration.
* Variables and methods use lowerCamelCase.
* Constants are ALL_CAPS.
* Falling through a switch requires a comment to indicate intention to fall through, all switch statements require a default case even if unused.
* Classes are 1 per file.  Create new files for additional classes.
* Classes are UpperCamelCase.

### How to make Eclipse do spaces!
Eclipse is maddening here, and has a couple fake options that make it sound like it might maybe insert spaces, but it's just toying with you. To make it actually insert spaces:

1. Open Preferences
2. Expand "Java" -> "Code Style" -> "Formatter"
3. Click "New..." to make a new profile, name it whatever you like
4. Change the dropdown "Tab Policy:" to "Spaces Only"
5. Set that formatter as your active formatter (might happen automatically after saving)