# Configure the Input Service
The input service [MonoGame.Randomchaos.Services.Input](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.Services.Input) is used to manage all your input devices. It's a central service that will manage GamePad, Keyboard, Mouse and Touch inputs. You don’t have to have them all configured, just the ones you need in your game. For example if you are writing a Desktop game, you may need them all, but if you are creating a mobile application then you probably won’t need the mouse, but you will want touch inputs, if you are writing a game for a console, you most likely will only want the GamePad.

What input methods you want is modular, you inject the ones you want when you instantiate the input manager, you could even write your own input module as they are interface based, all you need to do is implement the correct interface in your new module. For example a console may have a game pad that is not supported by the intrinsic MonoGame GamePad API, you can substitute the [MonoGame.Randomchaos.Input.Models.GamePad](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/blob/main/MonoGame.Randomchaos.Services.Input/Models/GamePadManager.cs) with one of your own that can interact with this unknown game pad.

In order to use the [InputHandlerService](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/blob/main/MonoGame.Randomchaos.Services.Input/Services/InputHandlerService.cs) you will need to add the MonoGame.Randomchaos.Services.Input pacakge to your project. I have a quick guide on how to add NuGet packages to your project [here](./Add-a-NuGet-Pacakage) if you have not done this before.

## Configure InputHandlerService
So, now that you have the package in your project, you can nw start using it. The first thing we need to do is create an instance of the input manager, this will automatically register it's self as a service in Game.Services, and add itself to the Game.Components list for you.

I tend to put all my service registrations in the constructor of my projects Game1 class like this.

```cs
public Game1()
{
    _graphics = new GraphicsDeviceManager(this);
    Content.RootDirectory = "Content";
    IsMouseVisible = true;

    new InputHandlerService(this, new KeyboardStateManager(this), new MouseStateManager(this));
}
```

As you can see, we can tell the input manager what input modules to use, in this case, we are using modules for both the keyboard and mouse.

## Property Injection
Now, in all the classes in my project that derive from Game, GameComponent or DrawableGameComponent, I like to give them a property so that they can get at either the input manager, or the input module, via the input manager that class requires access too.

So, with the above configuration in mind, we could do something like this to access the input manager directly.

```cs
IInputStateService _inputService { get { return Services.GetService<IInputStateService>(); } }
```

We can then do something like this to get keyboard input from the input manager like this.

```cs
if (_inputService.KeyboardManager.KeyDown(Keys.Escape))
{
    Exit();
}
```

Or, as stated above we could set properties up to go to the input module we want, like this.

```cs
 IKeyboardStateManager _kbInput { get { return _inputService.KeyboardManager; } }

 IMouseStateManager _msInput { get { return _inputService.MouseManager; } }
```

We can then get keyboard and mouse input like this.

```cs
if (_kbInput.KeyDown(Keys.Escape))
{
    Exit();
}

if (_msInput.LeftButtonDown)
{
    Exit();
}
```

## PreUpdate()
This is all well and good, but what if I want to capture not just if a mouse button or key is down, but if a key has been fully pressed or a mouse button actually clicked?

Well, the modules have the ability to do that, but first, in our class derived from Game (most likely your Game1 class) we need to add one more line to the Update function, and this MUST come before the base.Update and your checks for input either after the Game.Update call or in a game component's Update method.

```cs
_inputService.PreUpdate(gameTime);
base.Update(gameTime);
``` 

This is so that the modules can store what the last state was before it checks if a key or button has been pressed or clicked.

We can now change our input if statements to look for KeyPress and ButtonClicked like this.
```cs
protected override void Update(GameTime gameTime)
{
    _inputService.PreUpdate(gameTime);
    base.Update(gameTime);

    if (_kbInput.KeyPress(Keys.Escape))
    {
        Exit();
    }

    if (_msInput.LeftClicked)
    {
        Exit();
    }
}
```

Now, the exit will only fire if the Escape key has been down and then been released, or the left mouse button has been pressed down and then released.

## Input Module Interfaces & Concrete Implementations
Here is a list of the input module interfaces, there is a concrete class for each of these, but as stated above, you can write your own as long as you implement these interfaces.

### [IGamePadManager](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/blob/main/MonoGame.Randomchaos.Services.Interfaces/IGamePadManager.cs)
#### [GamePadManager](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/blob/main/MonoGame.Randomchaos.Services.Input/Models/GamePadManager.cs)
### [IKeyboardStateManager](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/blob/main/MonoGame.Randomchaos.Services.Interfaces/IKeyboardStateManager.cs)
#### [KeyboardStateManager](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/blob/main/MonoGame.Randomchaos.Services.Input/Models/KeyboardStateManager.cs)
### [IMouseStateManager](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/blob/main/MonoGame.Randomchaos.Services.Interfaces/IMouseStateManager.cs)
#### [MouseStateManager](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/blob/main/MonoGame.Randomchaos.Services.Input/Models/MouseStateManager.cs)
### [ITouchCollectionManager](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/blob/main/MonoGame.Randomchaos.Services.Interfaces/ITouchCollectionManager.cs)
#### [TouchCollectionManager](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/blob/main/MonoGame.Randomchaos.Services.Input/Models/TouchCollectionManager.cs)
