# Lab 4 - Adding phong lighting to the shader

This lab will modify the shader from [Lab Three](../3_Textures/lab.md) to add simple phong lighting.

## 1. Adding a light to the scene

Before we can consider calculating any lighting, our scene needs a light. To do this, go to the hierarchy and right click, then select `Light` &rarr; `Directional Light` as this lab will only cover calculating lighting from a directional light.

![An image showing a directional light being added](Tutorial/Image/1.webp)

If you see the message `Lighting has been disabled in at least one Scene view. Any changes applied to lights in the Scene will not be updated in these views until Lighting has been enabled again.`, simply go to the scene view and select the option highlighted below:

![An image showing the correct option](Tutorial/Image/2.webp)

Deselect the light and reselect it and the warning should be gone.

If the warning is not gone, feel free to fetch one of the execs and we can help you figure out why the warning won't disappear.

## 2. What is Phong lighting?

Phong lighting is a lighting model that splits lighting into three categories:

- Ambient: Light that is consistent across the entire scene,
- Diffuse: Light from where a light is shining directly on the object,
- Specular: Light from where the light is reflecting at sharp angles.

For this lab, we will only be concerned with ambient and diffuse lighting, to keep it simple.

Firstly, ambient lighting is usually represented simply as a constant value for the entire scene, which for our shader would effectively be a singular `float3` containing a dark-ish colour.

Secondly, diffuse lighting is calculated (for directional lights), by simply taking the light direction and calculating the dot product of that with the normal vector at a given point. Simply put, for any given point on the model, if the model is facing directly towards the light, the light from the light is 1.0, and as the model turns away from the light, that value decreases until it reaches -1.0.

This description is only a brief overview, since the maths behind how phong lighting is defined is slightly more complicated, but since this lab's focus is more on programming than theory, this simple explanation should suffice for now. If you feel that you do not understand Phong lighting at all from this description, feel free to ask an exec to explain it to you in more detail. If you would rather read a more formal and in-depth explanation of Phong lighting, refer to the [Phong reflection model Wikipedia page](https://en.wikipedia.org/wiki/Phong_reflection_model), as that contains an in-depth explanation of the concepts.

## 3. Adding a normal vector to the vertex data

## 4. Calculating Phong lighting

## 5. Committing changes

To commit your changes, open up a command prompt within the directory of your project similar to the end of section one of [Lab One](../1_Fork/lab.md), and input the following commands:

```
git add -A
```

then

```
git commit -m "Created an unlit coloured shader."
```

and then

```
git push
```