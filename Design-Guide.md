# Coding Standards
## Naming
| Type       | Convention | Example    |
| --------   | ---------- | -------    |
| File names | PascalCase | `res://Scripts/Core/ZETitle.gd` |
| Class names | PascalCase | `class_name ZELevelManager extends Node2D` |
| Nodes in the scene tree | PascalCase | `NewGameBtn` |
| Input action names | PascalCase | `is_action_pressed("MoveForward"):` |
| Signals | PascalCase | `signal InWater` or `signal PlayerExit(levelToGoTo: String)` |
| Functions | camelCase | `func restartRoom() -> void:` |
| Variables | camelCase | `var healthPoints: int = 10` |
| Enum names | camelCase | `enum playerStates { IDLE, MOVING }` |
| Enum options | CAPS | `enum playerStates { IDLE, MOVING }` |
| Constants | CAPS | `const MAXSPEED := 100` |
| Comments| only use 1 #| `# this is a comment` |

## Formatting
▶️  **Use spacing for easier readability.**
```GDScript
# DO ✔️ 
healthPoints = 10 + 5 + 63
func myFunction(param: int, param2: int) -> void:

# DO NOT ❌ 
healthPoints=10+5+63
func myFunction(param:int,param2:int)->void:
```
***
▶️  **Variables must have their data types set.**
```GDScript
# DO ✔️
var manaPoints := 10    # Inferred data typing (use whenever possible)
var healthPoints: int    # Static data typing

# DO NOT ❌ 
var money : int = 9999 
var cat = "Taco"
```
***
▶️  **Functions must have comments above them that describe what they do or how/when they are used.**

▶️  **If changes are made to a function, update comments to describe new purpose or functionality.**
```GDScript
# Called if the player fails to meet the objectives or requests a restart
func restartRoom() -> void:
    # code here
```
***
▶️  **Function parameters must be data-typed.**
```GDScript
func returnToLocation(coords: Vector2) -> void:
    # code
```
***
▶️  **Functions must define the type of data they return or if they are void.**
```GDScript
func restartRoom() -> void:
    # code here


func getHP() -> int:
    return healthPoints
```
***
▶️  **Insert two blank lines before function descriptions for easier readability.**
```GDScript
# Descriptive comment for functionOne
func functionOne() -> void:
    pass


# Descriptive comment for functionTwo
func functionTwo() -> void:
    pass
```


# Color Palette
![image](https://github.com/user-attachments/assets/c7582919-3c5c-476e-8563-165368073496)

Zoo Escape uses a 17-color palette consisting of the following hexcodes:
* 2E2C3B
* 3E415F
* 55607D
* 747D88
* 41DE95
* 2AA4AA
* 3B77A6
* 249337 - Green
* 56BE44 - Bright Green
* C6DE78
* F3C220 - Gold
* C4651C - Orange
* B54131 - Red
* 61407A - Faded Purple
* 8F3DA7 - Purple
* EA619D - Pink
* C1E5EA

# Artwork
* All artwork must use the colors from the [[color palette|Design-Guide#Color-Palette]].
* Assets intended to take one grid space in-game must be sized at 16 x 16 pixels.
  * Exceptions may be made for creatures and characters, but prior approval must be obtained.

# Fonts

# Sounds