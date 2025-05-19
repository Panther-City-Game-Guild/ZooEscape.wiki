## Coding Standards
### Naming
| Type       | Convention | Example    |
| --------   | ---------- | -------    |
| File names | PascalCase | ZETitle.gd |
| Class names | PascalCase | class_name ZELevelManager |
| Functions | camelCase | func restartRoom() -> void: |
| Variables | camelCase | var healthPoints: int = 10 |
| Signals | PascalCase | signal InWater or signal PlayerExit(levelToGoTo: String) |
| Constants | CAPS | const MAXSPEED: int = 100 |
| Enum Name | camelCase | enum playerStates { IDLE, MOVING } |
| Enum Options | CAPS | enum playerStates { IDLE, MOVING } |

### Formatting
▶️  **Use spacing for easier readability**
```
## DO ✔️ 
healthPoints = 10 + 5 + 63
func myFunction(param: int, param2: int) -> void:

## DO NOT ❌ 
healthPoints=10+5+63
func myFunction(param:int,param2:int)->void:
```

▶️  **Variables must have their data types set**
```
# DO ✔️
var manaPoints := 10    # Inferred data typing (use whenever possible)
var healthPoints: int    # Static data typing

# DO NOT ❌ 
var money : int = 9999 
var cat = "Taco"
```

▶️  **Insert two blank lines between functions**

▶️  **Functions must have comments above them that describe what they do/how/when they are used**
```
# Called if the player fails to meet the objectives or requests a restart
func restartRoom() -> void:
    # code here
```

▶️  **If changes are made to a function, the comments must be updated to reflect the changes**

▶️  **Function parameters must be data-typed**
```
func returnToLocation(coords: Vector2) -> void:
    # code
```

▶️  **Functions must define the type of data they return or if they are void**
```
func restartRoom() -> void:
    # code here


func getHP() -> int:
    return healthPoints
```


## Color Palette
![image](https://github.com/user-attachments/assets/c7582919-3c5c-476e-8563-165368073496)

Zoo Escape uses a 17-color palette consisting of the following hexcodes:
* 2e2c3b
* 3e415f
* 55607d
* 747d88
* 41de95
* 2aa4aa
* 3b77a6
* 249337
* 56be44
* c6de78
* f3c220
* c4651c
* b54131
* 61407a
* 8f3da7
* ea619d
* c1e5ea

## Artwork
* All artwork must use the colors from the [[color palette|Design-Guide#Color-Palette]].
* Assets intended to take one grid space in-game must be sized at 16 x 16 pixels.
  * Exceptions may be made for creatures and characters.

## Fonts

## Sounds