# Services
What I mean by 'Services' are classes that when instantiated are added to the Game.Service collection as well as the Game.Components collection. Once a service has been instantiated, it is then accessible from the Game.Services collection. So, for example, you have registered and configured the IInputStateService to have access to the keyboard with IKeyboardStateManager. You can put a property in your class that derives from GameComponent or DrawableGameCompinent that gets the service instance from the Game.Services collection like this:

```cs
protected IInputStateService _inputService { get { return Game.Services.GetService<IInputStateService>(); } }
```

You can then get a key press from that service like this:
```cs
if(_inputService.KeyboardManager.KeyPress(Keys.Q))
{
    // Do some stuff...
}
```

or, you could define a property in your class that just gets the IKeyboardStateManager component in the IInputStateService service like this:
```cs
protected IKeyboardStateManager _kbManager { get { return Game.Services.GetService<IInputStateService>().KeyboardManager; } }
```

and then check for the key press like this:
```cs
if(_kbManager.KeyPress(Keys.Q))
{
    // Do some stuff...
}
```

## ServiceBase<T>
See [MonoGame.Randomchaos.Services.Interfaces.ServiceBase<T>](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/blob/main/MonoGame.Randomchaos.Services.Interfaces/BaseClasses/ServiceBase.cs)

All my services derive from my own ServiceBase<T> class implementation. This in turn derived from the MonoGame intrinsic class GameComponent.

The class looks like this:
```cs

using Microsoft.Xna.Framework;

namespace MonoGame.Randomchaos.Services.Interfaces
{
    ///-------------------------------------------------------------------------------------------------
    /// <summary>   A service base. </summary>
    ///
    /// <remarks>   Charles Humphrey, 19/09/2023. </remarks>
    ///
    /// <typeparam name="T">    Generic type parameter. </typeparam>
    ///-------------------------------------------------------------------------------------------------

    public abstract class ServiceBase<T> : GameComponent 
    {
        ///-------------------------------------------------------------------------------------------------
        /// <summary>   Constructor. </summary>
        ///
        /// <remarks>   Charles Humphrey, 19/09/2023. </remarks>
        ///
        /// <param name="game"> The game. </param>
        ///-------------------------------------------------------------------------------------------------

        public ServiceBase(Game game) : base(game) 
        {
            game.Services.AddService(typeof(T), this);
            game.Components.Add(this);
        }
    }
}
```

Where T is the class you are creating that is deriving from ServiceBase<T>.

For example, the class definition of the Audio service looks like this:
```cs
public class AudioService : ServiceBase<IAudioService>, IAudioService
```

## Audio
See [MonoGame.Randomchaos.Services.Audio](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.Services.Audio)

This service package is used to manage all your audio calls, from playing music to playing sound effects and managing their volume independently and with a master volume.

### Audio Sample
> [!NOTE]
There is currently no sample. It's on my TODO list.

## Camera
See [MonoGame.Randomchaos.Services.Camera](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.Services.Camera)

This service package gives you a camera that can be used for both orthographic and perspective projection. There are a number of useful functions in here for making your camera look at a target, transform 3D world positions into 2D screen space coordinates and many more.

### Camera Sample
> [!NOTE]
There is currently no sample. It's on my TODO list. Though, this service is used in many samples.

## Coroutine
See [MonoGame.Randomchaos.Services.Coroutine](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.Services.Coroutine)

When XNA was no longer supported by Microsoft, I turned to Unity and to this day still use Unity either at work or for hobby projects. One of the many things I liked in Unity was the Coroutines, so this is my implementation of coroutines in MonoGame.

### Coroutine Sample
> [!NOTE]
There is currently no sample. It's on my TODO list. Though, this service is used in many samples.

## Encryption
See [MonoGame.Randomchaos.Services.Encryption](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.Services.Encryption)

Some of us might want to secure data via encryption, this service gives you the ability to do this. You may have a number of reasons for encrypting data, one could be a high score table, you don't want people just opening up your json or text file used to store the high scores and just editing it.

### Encryption Services
Currently there is only one type of encryption, but I intent to add more.

#### AesEncryptionService
Uses the intrinsic C# [Aes[(https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.aes?view=net-8.0) encryption class to encrypt and decrypt data.

### Encryption Sample
> [!NOTE]
There is currently no sample. It's on my TODO list.

## Input
See [MonoGame.Randomchaos.Services.Input](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.Services.Input)

This package has the InputHandlerService, this service can be configured to manage, GamePad, Keyboard, Mouse and Touch inputs.

### Input Sample
> [!NOTE]
There is currently no sample. It's on my TODO list. Though, this service is used in many samples.

## Interfaces
See [MonoGame.Randomchaos.Services.Interfaces](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.Services.Interfaces)

Pretty much all the interfaces implemented in all services are in the package.

> [!NOTE]
There are no samples for this, it's a supporting package.

## Noise
See [MonoGame.Randomchaos.Services.Noise](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.Services.Noise)

The noise package has services that are used to generate noise.

### KeijiroPerlinService
This service implements Keijiro's super handy perlin noise implementation which can be found [here](https://github.com/keijiro/PerlinNoise). It is based on the original implementation by [Ken Perlin](http://mrl.nyu.edu/~perlin/noise/).

### VoronoiNoiseService
This service can generate noise based on the Voronoi or Worely [noise function](https://en.wikipedia.org/wiki/Worley_noise).

### Noise Sample
> [!TIP]
See [Sample.MonoGame.Randomchaos.Services.Noise](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/Sample.MonoGame.Randomchaos.Services.Noise)

## Peer-To-Peer (P2P) Networking
See [MonoGame.Randomchaos.Services.P2P](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.Services.P2P)

This package has the P2PService service in it used to create P2P connections. For more information on peer-to-peer networking see [here](https://en.wikipedia.org/wiki/Peer-to-peer).

### P2P Sample
> [!Tip]
See [SampleMonoGame.Randomchaos.Services.P2P](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/SampleMonoGame.Randomchaos.Services.P2P)

## Scene Management
See [MonoGame.Randomchaos.Services.Scene](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.Services.Scene)

This package is home to the SceneService service used for scene management. There have been a few samples for XNA/MonoGame for scene management, but if I am honest, I never did like them very much. My implementation of a scene manager also integrates many of my other services and utilities.

### Scene Management Sample
> [!TIP]
See [Sample.MonoGame.Randomchaos.Services.Scene](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/Sample.MonoGame.Randomchaos.Services.Scene)
