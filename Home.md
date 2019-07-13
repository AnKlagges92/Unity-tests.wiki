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
* This class handles the components behaviour
* "Semi" Stateful class
  * Reference to UI components. ( Ej: Text )
  * NO additional states!
> class LevelTextUIPart
<br/> -> [SerializeField] Text _text;
<br/> -> public void SetText(int level)
<br/> -> public void SetText(int level, int maxLevel)

**UIController**
* This class subscribe to a single CONCEPT ( Ej: Level )
* Stateful class
  * Reference to UIController.Parts
  * Additional configurations ( Ej: ShowMaxLevel )
* This class needs to check for empty parts ( i.e NULL )
> class LevelUIController
<br/> -> private bool _showMaxLevel;
<br/> -> private Parts _parts;
<br/> -> LevelUIController(Parts parts, bool showMaxLevel)
<br/> -> public void Setup(LevelTextUIPart levelPart)

**UIController.Parts**
* This struct holds references to ALL POSSIBLE UIParts
* References could be empty ( i.e: NULL )
> public struct Parts
<br/> -> public LevelTextsUIPart LevelText;

**UIContainer** [ OPTIONAL ]
* This class helps dealing with frequent UIParts references
* This class is needed for PREFABs
* "Semi" Stateful class
  * Reference to UIPart
  * Reference to UIController
  * Reference to nested UIContainer
  * NO additional states!
> class LevelUIContainer : MonoBehaviour
<br/> -> [SerializeField] LevelTextUIPart _text;
<br/> -> private LevelUIController _controller;
<br/> -> public void SetupController()