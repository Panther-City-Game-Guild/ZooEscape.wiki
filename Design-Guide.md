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
![gamekid-deluxe-32x](https://github.com/user-attachments/assets/0261f7b8-15be-4571-af6d-aced38c4b71f)
![ZEPalette48](https://github.com/user-attachments/assets/c959d7f8-7f59-405d-84ae-ac2d8d853c3c)


Zoo Escape uses a 48-color palette consisting of the following hexcodes ([LINK](https://lospec.com/palette-list/gamekid-deluxe)):
* #000000
* #75706d
* #c4bdb9
* #fcfcfc
* #9adafc
* #1ea4fc
* #084eff
* #0325ab
* #33039c
* #4e36eb
* #7570ff
* #a3a8ff
* #e7c4ff
* #c787ff
* #9b04e0
* #540185
* #66014d
* #c20262
* #ed588a
* #f8a4c0
* #ffc2b8
* #ff8f73
* #f83800
* #61031f
* #942804
* #f06102
* #fa9c05
* #fadbaf
* #ffff91
* #fcc603
* #a17703
* #593a01
* #3c5701
* #74a802
* #b2de02
* #e0eb13
* #a7fc8b
* #5ce632
* #02a81d
* #01780f
* #016137
* #02a667
* #6bffbc
* #adffd8
* #17ffff
* #02c9c9
* #019494
* #024d66

# Artwork
* All artwork must use the colors from the [[color palette|Design-Guide#Color-Palette]].
* Assets intended to take one grid space in-game must be sized at 16 x 16 pixels.
  * Exceptions may be made for creatures and characters, but prior approval must be obtained.

# Fonts

# Sounds