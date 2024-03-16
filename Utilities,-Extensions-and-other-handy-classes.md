# Utilities, Extensions and other handy classes
Here I describe the other, none service based packages I have in here and describe what they do and point you at any samples I may have for them.

## Animation
This package ([MonoGame.Randomchaos.Animation](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.Animation)) has classes for animating 2D sprites and 3D skinned meshes. All the animators also use my content pipeline extension wich can be found [here](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.ContentPipelineExtensions)

### 2D Animation (Sprites)

#### 2d Animation Sample

> [!TIP]
See [Sample.MonoGme.Randomchaos.Animation2D](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/Sample.MonoGme.Randomchaos.Animation2D)

### 3D Animation (Skinned Meshes)

#### 3D Animation Sample
> [!TIP]
See [Sample.MonoGme.Randomchaos.Animation3D](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/Sample.MonoGme.Randomchaos.Animation3D)

## Entity Core Framework
This package ([MonoGame.Randomchaos.EFCore](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.EFCore)) has classes that help you create an EF Core data context for different data repositories. I have not put a lot of work into this so it is currently quite basic. 

### SQL Light DBContext

### EFCore Sample 
> [!TIP]
See [Samples.MonoGame.Randomchaos.EFCore](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/Samples.MonoGame.Randomchaos.EFCore)

## Extensions
This package ([MonoGame.Randomchaos.Extensions](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.Extensions)) has a number of classes that extend some MonoGame classes and structures with useful methods. There are also some extra vertex declarations on here too.

## Interfaces
This package ([MonoGame.Randomchaos.Interfaces](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.Interfaces)) has additional interfaces that are not covered in the Serivice.Interfaces pacakge.

## Java Web Token (JWT)
This package ([MonoGame.Randomchaos.Jwt](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.Jwt)) has classes configuring and generating JWT's.

## Kestrel Server
This package ([MonoGame.Randomchaos.KestrelServer](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.KestrelServer)) has classes that will set up a Kestrel server as a background service in your MonoGame project, you can then use this service to host pages that can be used to read in game data. My initial idea for this was for debugging my games as I develope them, but I think this could lead to some interesting ideas.

### Kestrel Server Sample
> [!TIP]
See [Sample.MonoGame.Randomchaos.KestrelServer](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/Sample.MonoGame.Randomchaos.KestrelServer)

## Mesh
I found the intrinsic MonoGame Model class hides elements I wanted to get at in my games, this package ([MonoGame.Randomchaos.Mesh](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.Mesh)) along with my content pipeline extensions can be used to get at all the mesh data.

## Physics
This package ([MonoGame.Randomchaos.Physics](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.Physics)) holds the physics engine I am currently working on based on the book **'Game Physics Engine Development: How to build a robust commercial-grade physics engine for your game'** by Ian Millington

### Physics Sample
> [!TIP]
See [MonoGame.Randomchaos.Physics](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/Samples.MonoGame.Randomchaos.Physics)

## Post Processing
This package ([MonoGame.Randomchaos.PostProcessing](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.PostProcessing)) has the classes I use for doing post processing.

## Post Processing Sample
> [!TIP]
See [Samples.MonoGame.Randomchaos.PostProcessing](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/Samples.MonoGame.Randomchaos.PostProcessing)

## 3D Primitives
This package ([MonoGame.Randomchaos.Primitives3D](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.Primitives3D)) has a number of basic meshes that are generated at run time that can be used when you are prototyping a game. There are a number of basic object, Cube, Sphere, Cylinder, Capsule, Plane etc.

### 3D Primitives Sample
> [!TIP]
See [Samples.MonoGame.Randomchaos.Primitives3D](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/Samples.MonoGame.Randomchaos.Primitives3D)

## UI
This package ([MonoGame.Randomchaos.UI](https://github.com/NemoKradXNA/MonoGame.Randomchaos.Services/tree/main/MonoGame.Randomchaos.UI)) has some basic UI components in it.

### UI Sample
> [!NOTE]
No sample as yet, it's on my TODO List
