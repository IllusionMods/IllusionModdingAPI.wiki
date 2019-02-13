Here's a structure of a typical plugin using KKAPI to add a new functionality to a character. We will use BecomeTrap as an example, you can see all source code from this page [here](https://github.com/ManlyMarco/KK_BecomeTrap/).

This is just an example of what worked well for me. You can use a different setup, but you will need to at least split out the controller.

The goal of the BecomeTrap plugin is to load different character animations based on a setting that is saved to the character card. The setting is configured in character maker.

## Project structure of BecomeTrap
These are all of the classes that the plugin uses. This structure allows separation of "business" code from interface code and "glue" code. This makes the code easier to understand and maintain.
- BecomeTrap.cs
- BecomeTrap.Hooks.cs
- BecomeTrapController.cs
- BecomeTrapGui.cs

### BecomeTrap.cs
This is the "glue" logic. It acts as an entry point of the plugin and takes care of registering the plugin and checking of dependencies or incompatibilities. Slightly simplified code below.
```c#
// Specify this as a plugin that gets loaded by BepInEx
[BepInPlugin(GUID, "Koikatsu: Become Trap", Version)]
[BepInDependency(Sideloader.Sideloader.GUID)]
public partial class BecomeTrap : BaseUnityPlugin
{
    public const string GUID = "marco.becometrap";
    // Be careful to not make const fields that can change public!
    // Read more: https://stackoverflow.com/questions/55984
    internal const string Version = "1.1";

    private void Start()
    {
        // Register your hooks (in this example contained in BecomeTrap.Hooks.cs)
        HarmonyInstance.Create(GUID).PatchAll(typeof(BecomeTrap.Hooks));
        
        // Register your logic that depends on a character.
        // A new instance of this component will be added to ALL characters in the game.
        // The GUID will be used as the ID of the extended data saved to character
        // cards, scenes and game saves, so make sure it's unique and do not change it!
        CharacterApi.RegisterExtraBehaviour<BecomeTrapController>(GUID);
    }
}
```
### BecomeTrap.hooks.cs
This part is highly dependant on your plugin. In this case the hooks check the BecomeTrapController.IsTrap property and load different assets based on that value.

Usually you will want to make a method that can figure out what character the fired hook is working on, and get that character's controller. For example:
```c#
private static BecomeTrapController GetController(Player player)
{
    // Controllers are added to the character's root gameobject.
    return player?.chaCtrl?.gameObject
        // It's safe to assume that if a ChaCtrl exists then all controllers have been added already.
        .GetComponent<BecomeTrapController>();
}
```

### BecomeTrapController.cs
This class is a controller of your custom function. This controller is a MonoBehaviour that is added to ALL characters spawned into the game. It provides many useful methods that abstract away the nasty hooks needed to figure out when a character is changed or how to save and load your custom data to the character card.

It's recommended to not use constructors, Awake or Start in controllers. Use OnReload instead.
```c#
public class BecomeTrapController : CharaCustomFunctionController
{
    internal bool IsTrap { get; set; }
    
    // OnCardBeingSaved is fired when the character information is being saved
    // It handles all types of saving (to character card, to a scene etc.)
    protected override void OnCardBeingSaved(GameMode currentGameMode)
    {
        // Only work for male characters (male is 0, female is 1)
        if (ChaControl.sex != 0) return;
        
        // Write your state to a new PluginData and save it with the SetExtendedData method
        // Avoid reusing old PluginData since we might no longer be pointed to the same character.
        var data = new PluginData();
        data.data.Add("IsTrap", IsTrap);
        data.version = 1;

        SetExtendedData(data);
    }

    // OnReload is fired whenever the character's state needs to be updated.
    // This might be beacuse the character was just loaded into the game, 
    // was replaced with a different character, etc.
    // Use this method instead of Awake and Start. It will always get called
    // before other methods, but after the character is in a usable state.
    // WARNING: Make sure to completely reset your state in this method!
    //          Assume that all of your variables are no longer valid!
    protected override void OnReload(GameMode currentGameMode)
    {
        // Again, only work for males
        if (ChaControl.sex != 0) return;
        
        // Explained in the Gui section below. Basically do not update state if we
        // are inside maker and user chose to not load data from the newly loaded card.
        if (BecomeTrapGui._loadToggle != null && BecomeTrapGui._loadToggle.Value != true) 
            return;
        
        // ALWAYS reset your properties/fields to their defaults - they might have
        // unexpected values in them for example because the character was swapped!
        IsTrap = false;
        
        // Use GetExtendedData to grab the state that you've saved above with SetExtendedData
        var data = GetExtendedData();
        
        // Validate that the data exists and is correct
        if (data != null
            && data.data.TryGetValue("IsTrap", out var val)
            && val is bool bVal)
        {
            // If everything looks correct, load the state
            IsTrap = bVal;
        }
    }
    
    // The above two methods are mandatory to implement.
    // Next, there are two optional functions that are used for
    // coordinate (outfit) cards (they are not used in BecomeTrap):
    
    // OnCoordinateBeingLoaded is fired whenever the player loads a
    // coordinate on top of the current character.
    protected override void OnCoordinateBeingLoaded(ChaFileCoordinate coordinate)
    {
        // Get the extended data that you've saved to the card
        var pluginData = GetCoordinateExtendedData(coordinate);
        
        /* Load the plugin data into your state. 
         * You can use the CurrentCoordinate property to figure out what
         * clothes set your character is wearing right now.
        */
    }
    
    // OnCoordinateBeingSaved is fired whenever the player saves your
    // current outfit to a coordinate card. 
    protected override void OnCoordinateBeingSaved(ChaFileCoordinate coordinate)
    {
        var pluginData = new PluginData();
        
        /* Write your state into the plugin data object. */
        
        // Save your plugin data into the card
        SetCoordinateExtendedData(coordinate, pluginData);
    }
}
```
### BecomeTrapGui.cs
This file deals exclusively with the character maker interface. It configures the necessary custom interface elements and forwards their values to the controller that's attached to the character loaded inside character maker.

In this case this part is made as a separate plugin. Doing this allows completely separating the interface code from the actual plugin functionality. It also allows you to not load the GUI code in CharaStudio.

```c#
// Maker can only be accessed from within the main game, so doing this will
// save us some performance in studio (the plugin will only get loaded in Koikatu.exe)
[BepInProcess("Koikatu")]
// Make sure to give the GUI plugin a similar but different GUID from the main plugin.
// The version should be the same.
[BepInPlugin(BecomeTrap.GUID + "_GUI", "Koikatsu: Become Trap GUI", BecomeTrap.Version)]
// Specify that you depend on the main plugin. In this case this isn't necessary but
// it's a good safety in case something goes wrong (e.g. main plugin fails to load).
[BepInDependency(BecomeTrap.GUID)]
public class BecomeTrapGui : BaseUnityPlugin
{
    private MakerToggle _toggleEnabled;
    // Internal so that the controller can access it.
    internal static MakerLoadToggle _loadToggle;

    private void Start()
    {
        // This event is fired every time the character maker is being loaded.
        // If user quits maker all of your registered controls will be destroyed.
        // This event will be fired to register the controls again next time maker opens.
        MakerAPI.RegisterCustomSubCategories += RegisterCustomSubCategories;
        
        // This event is fired every time a character card is loaded inside maker.
        // In this case it's used to update the interface with new values.
        // This event is only fired when inside the character maker.
        MakerAPI.ChaFileLoaded += (sender, args) => StartCoroutine(ChaFileLoadedCo());
        
        // Clean up after leaving maker. You want to return to the state 
        // you were in before maker was loaded.
        MakerAPI.MakerExiting += MakerExiting;
    }

    // An easy way to get the controller
    private static BecomeTrapController GetMakerController()
    {
        return MakerAPI.GetCharacterControl().gameObject
            .GetComponent<BecomeTrapController>();
    }

    private void RegisterCustomSubCategories(object sender, RegisterSubCategoriesEvent e)
    {
        // Only work in male maker
        if (MakerAPI.GetMakerSex() == 0)
        {
            // Add a toggle control at the bottom of the Parameter/Character screen.
            // If you want to make a custom setting screen, use e.AddSubCategory
            _toggleEnabled = new MakerToggle(
                MakerConstants.Parameter.Character,
                "Character is a trap or a futa (changes gameplay)", 
                this)
            e.AddControl(_toggleEnabled);
            
            // Subscribe to the value changed event of the toggle we just added
            // and forward the new value to the controller.
            // When the character is saved the controller will save this value
            // in its OnCardBeingSaved method.
            _toggleEnabled.ValueChanged.Subscribe(val => GetMakerController().IsTrap = val);

            // Add a toggle to the bottom of the character load screen
            // (to the partial load toggles).
            // To add a toggle to the coordinate load screen use e.AddCoordinateLoadToggle
            _loadToggle = e.AddLoadToggle(new MakerLoadToggle("BecomeTrap data"));
        }
    }

    private IEnumerator ChaFileLoadedCo()
    {
        // The ChaFileLoaded event is fired very early so you might need
        // to wait for next frame before reacting to it.
        yield return null;

        if (_toggleEnabled != null)
        {
            // Check if the user wants us to load the data from the new character
            if (_loadToggle.Value)
            {
                var ctrl = GetMakerController();
                // Pull in new values into our UI
                _toggleEnabled.Value = ctrl.IsTrap;
            }
        }
    }

    private void MakerExiting(object sender, System.EventArgs e)
    {
        // Reset our state to what we started with.
        // Very important for _loadToggle since the controller checks it on every load.
        _toggleEnabled = null;
        _loadToggle = null;
    }
}
```