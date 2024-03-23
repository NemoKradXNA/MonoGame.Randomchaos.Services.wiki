# Configure the Scene Service
The scene service [MonoGame.Randomchaos.Services.Scene](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.Services.Scene) is used to manage the scenes you create in your game. The scene is where you are going to put all your game logic, so splash scenes, options scenes, high score scene and the game scene.

In order to use the [SceneService](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/blob/main/MonoGame.Randomchaos.Services.Scene/Services/SceneService.cs) you will need to add the MonoGame.Randomchaos.Services.Scene pacakge to your project. I have a quick guide on how to add NuGet packages to your project [here](./Add-a-NuGet-Pacakage) if you have not done this before.

## Configure SceneService
Once the package is installed you can now set up the scene manager. This is done by creating an instance of the manager this will automatically register it's self as a service in Game.Services, and add itself to the Game.Components list for you. I tend to put my service creation calls in the constructor of my Game class like this.

```cs
public Game1()
{
    _graphics = new GraphicsDeviceManager(this);
    Content.RootDirectory = "Content";
    IsMouseVisible = true;

    new SceneService(this);
}
```

## Property Injection
In my game class I set up a property injection from the Game.Service so I can access the scene manager. When creating new scenes if you derive from the scene base classes this is already done for you in the base class, but you might want to create your own implementing the [IScene](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/blob/main/MonoGame.Randomchaos.Services.Interfaces/IScene.cs) interface. 

```cs
ISceneService sceneService { get { return Services.GetService<ISceneService>(); } }
```
All your game logic can now be put into scene classes. The scene manager will manage when they are loaded, you can transition from one scene to the next and generally have a lot more control over how your game is managed.

### Scene base Classes
The package comes with two base classes for scenes

* [SceneBase](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/blob/main/MonoGame.Randomchaos.Services.Scene/Models/SceneBase.cs)
* [SceneFadeBase](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/blob/main/MonoGame.Randomchaos.Services.Scene/Models/SceneFadeBase.cs)

#### SceneBase
This is also the base class for SceneFadeBase, it has all the base elements needed for a basic scene. When you add GameComponents or DrawableGameComponents, they now don't go into the Game.Components collection, they are managed by the scene. This is so, in the scene they can be loaded na dunloaded when the scene is loaded and unloaded. The class also has built in Property Injections to the input handler, audio manager, coroutines, camera and post processing for both scene and UI.

#### SceneFadeBase
As stated above, this derives from SceneBase, but also implements a fade mechanism, you could derive from this and override the scene fade mechanism to do your own fades, maybe a vertical or horizontal scene wipe like in Star Wars.

Now, using the game service, you can create a scene class with these base classes or your own implementing IScene, for example, a splash screen scene that plays some music and shows a logo before then going on to your menu scene may look something like this:

```cs
///-------------------------------------------------------------------------------------------------
/// <summary>   A splash scene. </summary>
///
/// <remarks>   Charles Humphrey, 19/09/2023. </remarks>
///-------------------------------------------------------------------------------------------------

public class SplashScene : SceneFadeBase
{

    /// <summary>   The font. </summary>
    private SpriteFont font;
    /// <summary>   The wait in seconds. </summary>
    float waitSeconds = 3;
    /// <summary>   True to waiting. </summary>
    bool waiting = false;

    /// <summary>   The next scene. </summary>
    protected string NextScene;

    ///-------------------------------------------------------------------------------------------------
    /// <summary>   Constructor. </summary>
    ///
    /// <remarks>   Charles Humphrey, 19/09/2023. </remarks>
    ///
    /// <param name="game">         The game. </param>
    /// <param name="name">         The name. </param>
    /// <param name="nextScene">    The next scene. </param>
    ///-------------------------------------------------------------------------------------------------

    public SplashScene(Game game, string name, string nextScene) : base(game, name) { NextScene = nextScene; }

    ///-------------------------------------------------------------------------------------------------
    /// <summary>   Initializes this object. </summary>
    ///
    /// <remarks>   Charles Humphrey, 19/09/2023. </remarks>
    ///-------------------------------------------------------------------------------------------------

    public override void Initialize()
    {
        font = Game.Content.Load<SpriteFont>("Fonts/font");
        base.Initialize();
    }

    ///-------------------------------------------------------------------------------------------------
    /// <summary>   Updates the given gameTime. </summary>
    ///
    /// <remarks>   Charles Humphrey, 19/09/2023. </remarks>
    ///
    /// <param name="gameTime"> The game time. </param>
    ///-------------------------------------------------------------------------------------------------

    public override void Update(GameTime gameTime)
    {
        if (State == SceneStateEnum.Loaded && !waiting)
        {
            coroutineService.StartCoroutine(WaitSecondsAndExit(waitSeconds));
        }

        if (State == SceneStateEnum.Loaded && (kbManager.KeysPressed().Length > 0 || msManager.LeftButtonDown || msManager.RightButtonDown))
        {
            sceneManager.LoadScene(NextScene);
        }

        base.Update(gameTime);
    }

    ///-------------------------------------------------------------------------------------------------
    /// <summary>   Draws the given game time. </summary>
    ///
    /// <remarks>   Charles Humphrey, 19/09/2023. </remarks>
    ///
    /// <param name="gameTime"> The game time. </param>
    ///-------------------------------------------------------------------------------------------------

    public override void Draw(GameTime gameTime)
    {

        GraphicsDevice.Clear(Color.Black);

        _spriteBatch.Begin(SpriteSortMode.Immediate, BlendState.NonPremultiplied, SamplerState.PointWrap);

        _spriteBatch.Draw(Game.Content.Load<Texture2D>("Textures/BG1"), new Rectangle(0, 0, GraphicsDevice.Viewport.Width, GraphicsDevice.Viewport.Height), Color.White);

        string str = $"This is a splash screen, press any key or click the mouse to exit, or wait {waitSeconds} seconds.";
        Vector2 pos = (new Vector2(GraphicsDevice.Viewport.Width, GraphicsDevice.Viewport.Height) - font.MeasureString(str)) / 2;
        
        _spriteBatch.DrawString(font, str, pos, Color.Black);

        _spriteBatch.End();

        base.Draw(gameTime);

        DrawFader(gameTime);
    }

    ///-------------------------------------------------------------------------------------------------
    /// <summary>   Wait seconds and exit. </summary>
    ///
    /// <remarks>   Charles Humphrey, 19/09/2023. </remarks>
    ///
    /// <param name="seconds">  The seconds. </param>
    ///
    /// <returns>   An IEnumerator. </returns>
    ///-------------------------------------------------------------------------------------------------

    protected IEnumerator WaitSecondsAndExit(float seconds)
    {
        waiting = true;
        yield return new WaitForSeconds(Game, seconds);

        if (State == SceneStateEnum.Loaded)
            sceneManager.LoadScene(NextScene);

    }
}
```

## Adding Scenes
Once you have your scenes created, you need to tell the scene manager all about them, this can be done in your class that derived from Game like this:

```cs
protected override void Initialize()
{
    // add our scenes..
    sceneService.AddScene(new SplashScene(this, "splashScene", "titeSplash"));
    sceneService.AddScene(new TitleSplashScreen(this, "titeSplash", "mainMenu"));
    sceneService.AddScene(new MainMenuScene(this, "mainMenu"));
    sceneService.AddScene(new OptionsScene(this, "optionsScene"));
    sceneService.AddScene(new GameScene(this, "gameScene"));

    base.Initialize();
}
```

You can then set the starting scene like this:

```cs
protected override void LoadContent()
{
    _spriteBatch = new SpriteBatch(GraphicsDevice);

    // TODO: use this.Content to load your game content here
    sceneService.LoadScene("splashScene");
}
```

Now you are ready to go and create your own scenes and use the SceneService to manage them.

There is a full sample for this [here](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/Sample.MonoGame.Randomchaos.Services.Scene).
