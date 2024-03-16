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

and ten check for the key press like this:
```cs
if(_kbManager.KeyPress(Keys.Q))
{
    // Do some stuff...
}
```

## ServiceBase<T>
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