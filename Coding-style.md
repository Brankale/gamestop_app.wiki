These rules under certain circumstances can be counterproductive so they musn't be followed every time.
Despite this, try to follow them as much as you can to make the code uniform.

### General
- Print the message `className.methodName : not implemented` in unimplemented methods
- Print the message `className.methodName : message` every time you use Log class
- Put curly brackets (`{` and `}`) in while/if/for also if there's one operation

### Variable naming: Hungarian notation + UpperCamelCase
- Globals: g*
- Class members: m*
- Statics: s*

example: String mThisIsAnExample = new String();

### Example of code
![code-style](https://user-images.githubusercontent.com/45881310/60490763-7c46d880-9ca7-11e9-9cde-a3028fd42dd1.png)

### Comments
- Use `//` to comment (Android Studio: `CTRL + /` of the numeric pad), never use `/**/`
- Use `/**/` just to write JavaDoc
- If you have to comment or place a commented code snippet, include the reasons to do that in the comment
- Use `// TODO:` when something isn't implemented, isn't finished or must be modified

### Don't use comments
- to divide parts of the code (ex. `// -------` )
- to make something more appealing (ex. `// **********`
                                        `// ** OKAY **`
                                        `// **********` )