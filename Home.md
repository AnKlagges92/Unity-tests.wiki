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
* This class handles the components
* HOW is change being handled?
* Stateful class - Reference to UI components
> class LevelTextUIPart
<br/> -> [SerializeField] Text _text;
<br/> -> public void SetText(int level)
<br/> -> public void SetText(int level, int maxLevel)

**UIController**
* This class handles a single CONCEPT
* WHEN is change being triggered?
* Subscribe to Events, ObservableValue, etc..
* Stateful class - Reference to UIController.Parts
> class LevelUIController
<br/> -> private Observable<int> _level;
<br/> -> private Observable<int> _maxLevel;
<br/> -> public void Setup(LevelTextUIPart levelPart)

**UIController.Parts**
* This stuct holds reference to ALL POSSIBLE UIParts
* References could be empty ( i.e: NULL )
> public struct Parts
<br/> -> public LevelTextsUIPart LevelText;

**UIContainer**
* Stateful class ( Referencias a UIPart, UIController & UIContainer )
* Encargada de manejar una ventana o sección
* Permitirá correr corutinas que morirán con el popup.
> class ProfileUIContainer : MonoBehaviour
<br/> -> [SerializeField] LevelTextUIPart _levelText;
<br/> -> private LevelUIController _levelController;
<br/> -> public void SetupControllers()