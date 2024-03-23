# Configure the Audio Service
The audio service [MonoGame.Randomchaos.Services.Audio](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.Services.Audio) is a pretty simple service that will help manage music and sound effect (SFX) output. You can control the sound volume, pitch and pan as you would any MonoGame sounds, but you can also control the master volume of SFX and music, and an overarching master volume that will control them both.

For example, you may have you in game music playing at 50% and your sound effects at 100%, if you set the master volume to 50%, music will play at 25% and SF at 50%. Set the master volume to 0%, they both play at 0%

In order to use the [AudioService](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/blob/main/MonoGame.Randomchaos.Services.Audio/Services/AudioService.cs) you will need to add the MonoGame.Randomchaos.Services.Audio pacakge to your project. I have a quick guide on how to add NuGet packages to your project [here](./Add-a-NuGet-Pacakage) if you have not done this before.

## Configure AudioService
Once the package is installed you can now set up the audio manager. This is done by creating an instance of the manager this will automatically register it's self as a service in Game.Services, and add itself to the Game.Components list for you. I tend to put my service creation calls in the constructor of my Game class like this.

```cs
public Game1()
{
    _graphics = new GraphicsDeviceManager(this);
    Content.RootDirectory = "Content";
    IsMouseVisible = true;

    new AudioService(this);
}
```

## Property Injection
Now, in all the classes in my project that derive from Game, GameComponent or DrawableGameComponent, I like to give them a property so that they can get at either the audio manager.

So, we could do something like this to access the audio manager directly.

```cs
IAudioService _audio { get { return Services.GetService<IAudioService>(); } }
```

We can now use the audio manger to play music or a sound effect, for example, to play music, we could call the following in our game update method.

```cs
if (!_audio.IsMusicPlaying)
{
    _audio.PlaySong("Audio/Music/soundtrack1");
}
```

It's pretty simple to use and I think the methods are strait forward enough.

