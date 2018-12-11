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
Устанавливает глобальные переменные, видимые в классах, которые являются членом класса App

#### Parameters:
| Name  | Type   | Default value | Description             |
|-------|--------|---------------|-------------------------|
| name  | String | -             | Global variable's name  |
| value | All    | -             | Global variable's value |

#### Example
```javascript
const engine = new RPGinia();
const app = new engine.App();

app.setGlobalVariable("testVariable", 4324);
```

***

### getGlobalVariable(name)
Возвращает объект, найденный за именем из аргумента. Полезен в файлах контроллера игрового уровня.

#### Example
```javascript
const engine = new RPGinia();
const app = new engine.App();

app.setGlobalVariable("testVariable", 4324); // Setting up the global variable
console.log(app.getGlobalVariable("testVariable")) // Returns: { name: "testVariable", value: 4324 }
```

#### Returns
Object - created global variable
* name - created global variable name
* value - created global variable value

## Properties
- Loaders
- World
- Keyboard
- AudioMangaer
- Rectangle

get Loaders() { return this._loaders }
get World() { return this._world }
get Keyboard() { return this._keyboard }
get AudioManager() { return this._audioManager }
get Rectangle() { return this._rectangle }

get canvas() { return this._canvas }
get context() { return this._context }

get globalVariables() { return this._globalVariables }