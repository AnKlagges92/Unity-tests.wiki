# Welcome to the Unity-tests wiki!

* The proyect will be separated in several scenes. 
* The scripts will be contained in a folder named as the scene
* The **Project Scrotum** folders contains common assets, that are not being tested here

## UI Architecture
* This is a way of scripting the content of UI panels.
* This is independant on how the UI panels are called. (i.e. UIManager)
* Most useful when building scripts that are used several times on different prefabs.

### Pros & Cons
&#x2714; **Less code duplication** Controller handle all variations on the same script.
<br/> &#x2714; **Code reuse** Parts are game independant.
<br/> &#x2714; **Separations of concerns** Part/Controller/Container handle components/concepts/UI.
<br/> &#x2714; **Less innecesary fields** in the inspector.
<br/> &#x2714; **Centralization**. Containers have all references and configurations.
<br/> &#x2714; **Knowledge of prefabs variations** in code.
<br/>
<br/> &#x274C; **Require a slight setup**. Controller and container are always needed. 
<br/> &#x274C; **Require drawers** for a smooth visualization. [OPTIONAL]
<br/> &#x274C; **Require maintenance** of fields names for prefabs variations. (Only when more than 1 variation)

### How it works?
class **UIPart**
* Handles the components behaviour
* Stateful
  * Reference to UI components. ( Ej: Text )
  * Additional LOCAL configurations ( Ej: ShowMaxAmount )
> class AmountUIPart
<br/> -> [SerializeField] Text _amountText;
<br/> -> [SerializeField] Text _maxAmountText;
<br/> -> public void Set(int amount, int maxAmount = 0)

class **UIController**
* Subscribe to a single CONCEPT ( Ej: Level )
* Stateful
  * Reference to UIController.Parts
  * Additional configurations ( Ej: Style )
* This class needs to check for empty parts ( i.e NULL )
> class LevelUIController
<br/> -> private UIStyle _style; // struct LevelUIController.UIStyle
<br/> -> private Parts _parts;
<br/> -> LevelUIController(Parts parts, UIStyle style)

struct **UIController.Parts**
* Holds references to ALL POSSIBLE UIParts
* References could be empty ( i.e: NULL )
> struct Parts
<br/> -> public AmountUIPart LevelAmount;

class **UIContainer** : MonoBehaviour [ OPTIONAL ]
* Helps dealing with frequent UIParts references
* This class is needed for PREFABs
* "Semi" Stateful
  * Reference to UIPart
  * Reference to UIController
  * Reference to nested UIContainer
  * NO additional states!
> class LevelUIContainer : MonoBehaviour
<br/> -> [SerializeField] AmountUIPart _levelAmount;
<br/> -> private LevelUIController _controller;
<br/> -> public void SetupController()