# Home
Welcome to the JAdvancedNoise wiki!

JAdvancedNoise is an open-source Java library for creating customized Noise. It is a fairly simple library to use, for examples on how to use it see the Usage section.

## Usage

JAdvancedNoise is built upon OOP principles. Each Noise "Map" (actually an object) contains a list of modifiers. These modifiers are mathematical functions that are applied to the Noise one by one. By default, Noise will start with a default value of 0. It is recommended that you use a rather large beginning Modifier such as `ModSphere`. When you've finished applying the Modifiers use the `get()` function and specify the coordinates that you would like to sample. See the following code for a full example.

    Noise noise = new Noise();
    ModSphere sphere = new ModSphere();
    
    sphere.setCenterX(5f).setCenterY(5f).setRadius(10f);
    noise.applyModifier(sphere);
    
    float val = noise.get(3f, 6f);

## Contributions

Contributions are welcomed! Don't be afraid to add a `Modifier` that you feel is missing, utility methods for ease of use, or even editing this wiki. When you've finished adding a feature, create a pull request and it'll be reviewed as soon as possible.