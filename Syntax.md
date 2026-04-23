| Symbol | Meaning | Example(s) |
| - | - | - |
| `plugin:function(args)` | Defines a function for items to be evaluated against. | `type(diamond)`, `hopplet:name("Secret Item")` |
| `&` | Two or more conditions must all be true. | `type(diamond_sword) & ench(sharpness)` |
| `\|` | Any of two or more conditions must be true. | `type(gold_ingot) \| thrower(Fruitloopins)` |
| `!` | Negates a statement. | `!enchanted()` |
| `()` | Defines an expression to be evaluated separately. | `type(gold_ingot) \| (author(Fruitloopins) & generation(copy_of_copy))`
| `"` | Indicates that an argument should be treated as a literal string including spaces. Its good practice to use this for all arguments. | `ench("sharpness >= 4")`