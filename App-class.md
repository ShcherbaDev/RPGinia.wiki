Includes main methods to work with engine.

## Parameters:
| Name                    | Type    | Default value                      | Description               |
|-------------------------|---------|------------------------------------|---------------------------|
| title                   | String  | RPGinia app                        | App title                 |
| canvas                  | Object  | `document.querySelector("canvas")` | Defines an app playground |
| sizes                   | Array   | [800, 600]                         | Playground sizes          |
| isImageSmoothingEnabled | Boolean | true                               | Enable image smoothing    |

## Methods
### clearPlayground()
Clears the playground

### setGlobalVariable(name, value)
Arguments