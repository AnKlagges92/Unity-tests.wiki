# Welcome to the Unity-tests wiki!

* The proyect will be separated in several scenes. 
* The scripts will be contained in a folder named as the scene.
* The **Project Scrotum** folders contains common assets, that are not being tested here.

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
<br/> &#x274C; **Require name syncronization** of fields for prefabs variations. (Only when more than 1 type)

### How it works?

**UIContainer**
* MonoBehaviour that handles a panel or prefab.
* Build *UIController*s.
* Contain references to all *UIPart*s.
* Can contain references to nested *UIContainer*s. ( e.g. CharacterPanel ---> LevelUIContainer )
* Can Contain references to configuration. ( e.g. Type )
> class LevelUIContainer : MonoBehaviour
<br/> -> [SerializeField] AmountUIPart _levelAmount;
<br/> -> private LevelUIController _controller;
<br/> -> public void SetupController()
<br/>

**UIController**
* Script that handles a game concept/system. ( e.g. Level )
* *UIPart* dependency can be injected.
* Configuration dependencies can be injected. ( e.g Style )
* Safe access, references can't be empty. ( i.e. null )
> class LevelUIController
<br/> -> private Parts _parts;
<br/> -> private UIStyle _style;
<br/> -> LevelUIController(Parts parts)
<br/> -> public void Setup(UIStyle style)
<br/>

**UIController.Parts**
* Inspector data that is used by the *UIController*s.
* Can configure different setup of fields to support multiple *UIContainer*s.
* Contain references to *UIPart*s.
* Unsafe access, references could be empty. ( i.e: null )
> [Serializable]
<br/>class Parts
<br/> -> public AmountUIPart LevelAmount;
<br/>

**UIPart**
* Script that handles *Component*/s.
* Game independant, can be reused.
* Contain references to *Component*/s. ( e.g. UI.Text )
* Can contain references to configurations. ( e.g. ShowMaxAmount )
>[Serializable]
<br/>class AmountUIPart
<br/> -> [SerializeField] Text _amountText;
<br/> -> [SerializeField] Text _maxAmountText;
<br/> -> public void Set(int amount, int maxAmount)
<br/>

**UIPartsDrawer** [OPTIONAL]
* Script that handles the inspector visualization.
* Require name syncronization with *UIController.Parts*.
* Can ihnerit from BaseUIPartsDrawer, which support the type field. ( e.g. EEditor _fields )
> [CustomPropertyDrawer(typeof(LevelUIController.Parts), true)]
<br/>class LevelUIPartsDrawer : BaseUIPartsDrawer
<br/> -> private const string kLevelAmountField = "LevelAmount";
<br/> -> protected override string[] GetFields(int type)