# How to add a NuGet package to my project...

I have had a few people ask how to do this since I started publishing my packages as NuGet packages. I thought it was something all C# developers know about, and I guess it is if you do it for a living, or have been coding for a while in the hobby, but if you are new to Visual Studio, you’re learning C# and MonogGame, it's not that obvious on how to add them, or even where to find them.

So, the idea of this tutorial is to cover the basics of adding a package into your MonoGame project (this will work for any C# project, not just MonoGame)

I'll start by creating a new project in Visual Studio.

![image](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/assets/2579338/d3ccb7af-a304-48fe-8e63-a452db5dcfe9)

I am going to select the type of MonoGame project I want to make, in this case a Cross-Platform project.

![image](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/assets/2579338/3e18ab66-0860-4644-b4bb-b37ff6f5a55f)

Once my project has been created, I can start adding in some NuGet packages.

## Manage NuGet packages...
In your project you should be able to see an item called Dependencies, if we right click this we get a popup menu like this.

![image](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/assets/2579338/9f910583-371c-460f-976a-023fd6197164)

We can now select 'Manage NuGet packages...' and this will open up the NuGet package manager for your project, and it will look something like this.

![image](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/assets/2579338/84315bb4-526b-4135-a69d-a2b8e0680e26)

As you can see, there are already two packages installed for the project, these are added by the MonoGame template we selected when creating the project.

Now, we want to find a NuGet package to add to our project, let’s see if we can add the MonoGame.Randomchaos.Audio package.

### Browse Packages
At the top of the NuGet package manager, we can see it has three tabs, 'Browse', 'Installed' and 'Updates', we are going to select the 'Browse' tab.
The manager will go off and get an un filtered list of NuGet packages, not sure what the default filter criteria is, maybe most popular? In any case, you will get a screen that looks something like this.

![image](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/assets/2579338/d8a9c31e-2941-4fa8-b3c3-2dfceb9c7ba0)

We can see at the top, we can enter some search criteria, let’s enter, 'MonoGame.Randomchaos', this will return us ALL packages that start with this criteria.

![image](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/assets/2579338/bd5ac08b-ba51-4834-8f7a-e75ad0b291bf)

We can now either scroll down until we find the package we want, or because we know the name of the package we are after, just enter its full name in the search criteria.

![image](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/assets/2579338/4382d0bc-fd7a-4912-8d95-9c1ab642a864)

We can now click on this package to get information about it, when we do the right hand panel is populated.

![image](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/assets/2579338/48d74f19-90e0-4ff5-8e09-f73f072a58c3)

We can now either look at the different versions (this has some that are depricated, no longer supported, or had a bug in it)

![image](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/assets/2579338/399a400c-55ba-45ce-a15d-02f8fe770429)

Or, we can just hit the 'Install' button, visual Studio will pop open an output window so you can see the progress of the install, and any errors if they occur, and another window informing you what the package will install.

![image](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/assets/2579338/3d9f010f-38eb-49d7-aefb-80fbea1f6e56)

You can see here the Audio package also uses other packages, click Apply if you are happy with the items to be installed. In some cases Visual Studio will pop another window showing the license agreement for the elements you are installing. At the time of writing I have not attached a license to my packages, so, it should just install.

The output window will read something like this.

![image](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/assets/2579338/8fbb1289-e640-458b-9d72-5c1fbe42828b)


If all goes well, the package is then part of our project. If you expand Dependencies and Packages in the Solution explorer, you should see the package is now in your project, you should see it in the 'Installed' tab of the NuGet Manager window too.

![image](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/assets/2579338/bdd05ee4-2487-49fe-a5c8-f986c83839ef)

And that's it, you can now start using the package you installed. In the case of the Audio service like this.

```cs
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Graphics;
using Microsoft.Xna.Framework.Input;
using MonoGame.Randomchaos.Services.Audio;
using MonoGame.Randomchaos.Services.Interfaces;

namespace TutoralProject
{
    public class Game1 : Game
    {
        private GraphicsDeviceManager _graphics;
        private SpriteBatch _spriteBatch;

        private IAudioService _audio {get { return Services.GetService<IAudioService>(); } }

        public Game1()
        {
            _graphics = new GraphicsDeviceManager(this);
            Content.RootDirectory = "Content";
            IsMouseVisible = true;

            new AudioService(this);
        }

        protected override void Initialize()
        {
            // TODO: Add your initialization logic here

            base.Initialize();
        }

        protected override void LoadContent()
        {
            _spriteBatch = new SpriteBatch(GraphicsDevice);

            // TODO: use this.Content to load your game content here
        }

        protected override void Update(GameTime gameTime)
        {
            if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed || Keyboard.GetState().IsKeyDown(Keys.Escape))
                Exit();

            // TODO: Add your update logic here
            if (!_audio.IsMusicPlaying)
            {
                _audio.PlaySong("Audio/Music/soundtrack1");
            }

            base.Update(gameTime);
        }

        protected override void Draw(GameTime gameTime)
        {
            GraphicsDevice.Clear(Color.CornflowerBlue);

            // TODO: Add your drawing code here

            base.Draw(gameTime);
        }
    }
}
```

I hope this helps you get started with NuGet packages in your projects.
