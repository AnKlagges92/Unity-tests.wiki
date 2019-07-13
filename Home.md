# Welcome to the Unity-tests wiki!

* The proyect will be separated in several scenes. 
* The scripts will be contained in a folder named as the scene
* The **Project Scrotum** folders contains common assets, that are not being tested here

## UI Architecture
* This is a way of scripting the content of UI panels.
* This is independant on how the UI panels are called.

### Pros & Cons
&#x2705; Allows **code reuse** at different abstraction levels (UIPart & UIContainer)
<br/> &#x2705; It's simple to add/remove components/features
<br/> &#x2705; Allows showing in the inspector exactly the required references (without optional/unused references)
<br/>
<br/> &#x274C; <span style="color:blue">A little bit of extra code needs to be written</span> 



### How it works?
**UIPart**
* Encargada de manejar componentes
* Tendrán las referencias a los componentes
* Permitirán manejar (idealmente) una única acción
> class LevelTextUIPart
<br/> -> public void SetText(int level)
<br/> -> public void SetText(int level, int maxLevel)

**UIController**
* Encargada de manejar un único concepto  
* Se les inyectara los UIPart
* Tendrá la data relacionada
> class LevelUIController
<br/> -> private int _level;
<br/> -> public void Setup(LevelTextUIPart levelPart)
<br/> -> public void OnLevelChange(int level)

**UIContainer**
* Encargada de manejar una ventana o sección
* Heredará de MonoBehaviour
* Tendrá las referencias a otros UIContainer y a las UIPart necesarias para los UIController
* Permitirá correr corutinas que morirán con el popup.
> class ProfileUIContainer
<br/> -> public void Setup(LevelTextUIPart levelPart)
<br/> -> public void OnLevelChange(int level)
* Ejemplo: ProfileUIContainer, encargado de manejar el perfil del jugador (incluyendo el level)
