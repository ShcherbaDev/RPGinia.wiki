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

***

### setGlobalVariable(name, value)
Устанавливает глобальные переменные, видимые в классах, которые являються членом класса App

#### Arguments
| Name  | Type   | Default value | Description             |
|-------|--------|---------------|-------------------------|
| name  | String | -             | Global variable's name  |
| value | All    | -             | Global variable's value |

#### Returns
Object
* name - created global variable name
* value - created global variable value

***

### getGlobalVariable(name)
Возвращает объект, найденный за именем из аргумента.

#### Returns
Object {
    name,
    value
}