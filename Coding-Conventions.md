Code Conventions

Follow the standard Google Java Style, found [(https://google.github.io/styleguide/javaguide.html](here), with a single exception of indentation.  Default indentation (4 spaces) can be used instead of 2 spaces for each block.

Some highlights of the style:
[*]Braces are K&R style.  This means the opening brace is on the same line as the code beginning the block, and the closing brace is on its own line.
[*]Braces are always used, even if not required by the compiler.  Even if there is only a single line of code in the block, enclose it in braces.
[*]One statement per line.
[*]Column limit of 100 characters per line.  Line break the line if a statement exceeds this.  There are a few exceptions, which can be found in the style guide if necessary.
[*]One variable per declaration.
[*]Variables and methods use lowerCamelCase.
[*]Constants are ALL_CAPS.
[*]Falling through a switch requires a comment to indicate intention to fall through, all switch statements require a default case even if unused.
[*]Classes are 1 per file.  Create new files for additional classes.
[*]Classes are UpperCamelCase.