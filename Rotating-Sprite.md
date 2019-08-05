![RotatingSprite](https://user-images.githubusercontent.com/263776/62498083-a8241500-b7a3-11e9-8ff0-0b348941517f.gif)

One of the simplest transformations we can apply to an object (besides translating) is the rotation. Achieving this with Tiny is very simple. 

1) Create a new **Component** named Rotate. The component definition should be similar to our example [here](https://github.com/ArturoNereu/TinyCookbook/blob/master/Assets/Recipes/SpriteRotation/Scripts/Rotate.cs).

2) Add the **Rotate** Component to the Entity you want to rotate. 

3) Create a new **C# System** named **RotateSpriteSystem** in your Tiny project. For a basic rotation around the entity's center, see [this system](https://github.com/ArturoNereu/TinyCookbook/blob/master/Assets/Recipes/SpriteRotation/Scripts/RotateSpriteSystem.cs).