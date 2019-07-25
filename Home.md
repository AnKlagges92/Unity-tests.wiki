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

**UIContainer**
* MonoBehaviour that handles a panel or prefab
* Build *UIController*s
* Contain references to all *UIPart*s
* Can contain references to nested *UIContainer*s ( e.g. CharacterPanel ---> LevelUIContainer )
* Can Contain references to configuration ( e.g. Type )
> class LevelUIContainer : MonoBehaviour
<br/> -> [SerializeField] AmountUIPart _levelAmount;
<br/> -> private LevelUIController _controller;
<br/> -> public void SetupController()

**UIPart**
* Script that handles UI component or components.
* Game independant, can be reused.
* Contain references to UI components. ( e.g. Text )
* Can contain references to configurations. ( e.g. ShowMaxAmount )
> class AmountUIPart
<br/> -> [SerializeField] Text _amountText;
<br/> -> [SerializeField] Text _maxAmountText;
<br/> -> public void Set(int amount, int maxAmount = 0)

**UIController**
* Script that handles a game concept/system ( e.g. Level )
* Parts dependency can be injected
* Configuration dependencies can be injected ( e.g Style )
* Safe access, there's no need to check for empty parts ( i.e. null )
> class LevelUIController
<br/> -> private UIStyle _style; // struct LevelUIController.UIStyle
<br/> -> private Parts _parts;
<br/> -> LevelUIController(Parts parts, UIStyle style)

struct **UIController.Parts**
* Holds references to ALL POSSIBLE UIParts
* References could be empty ( i.e: NULL )
> [Serializable]
<br/>public classParts
<br/> -> public AmountUIPart LevelAmount;