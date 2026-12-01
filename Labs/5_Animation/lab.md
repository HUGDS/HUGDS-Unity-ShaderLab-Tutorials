# Lab 5 - Simple animation

This lab will modify the shader from [Lab Four](../4_Lighting/lab.md) to add a simple repeating animation to the colour.

## 1. Adding a second colour parameter

Before we can start animating between two colours, we need to actually have two colours to animate between. From previous labs, your shader should already have one colour input, so to add a second colour input, simply duplicate that existing code as shown below:

```shaderlab
// This defines the name of our shader
Shader "MyShaders/MyShader"
{
    // These are the parameters that will show up in the material properties
    Properties
    {
        _MainTex("Texture", 2D) = "white" {}
        _Colour("Colour", Color) = (1, 1, 1, 1)
        _ColourTwo("Colour Two", Color) = (1, 1, 1, 1) // NEW
    }

    // The one and only subshader of this shader
    // One shader may contain multiple subshaders
    SubShader
    {
        ...

        // This keyword tells unity that this section until "ENDCG" is actual code and not configuration
        CGINCLUDE

        ...

        // Properties
        sampler2D _MainTex;
        float4 _Colour;
        float4 _ColourTwo; // NEW

        ENDCG

        ...
}
```

Go back to Unity and make sure the shader still compiles. If it does, you can now move onto the next step.

## 2. Using time to interpolate between them

Now we can animate a looping pattern of fading between the two colours. To do this we will use the built-in shader variable `_SinTime`, which is the sine of the Unity's built-in timer, meaning that it moves between -1.0 to 1.0 repeatedly over time.

Modify the fragment function as shown below:

```shaderlab
float4 frag (v2f input) : SV_Target
{
    ...

    // Declare output
    float4 output = float4(0, 0, 0, 1);

    // Add colour
    output.xyz = lerp(_Colour.xyz, _ColourTwo.xyz, (_SinTime.w / 2.0f + 0.5f));

    ...
}
```

In the above code, we have moved the passing of colour to a new line just to help with readability. As for the line itself, let's once again read it one part at a time to understand what is going on:

`output.xyz = lerp(..., ..., ...);`

`lerp` is a function provided by Unity that takes in three values:

- A start point,
- End point,
- Progress.

`lerp` then returns a point in the same format as the start and end point (in this case `float3`) that is equal to saying "a point that is progress-percent towards end point, starting from start point". Simply put, given a value between 0.0 to 1.0 for progress, `lerp` returns a point that far between the start and end points.

`output.xyz = lerp(_Colour.xyz, _ColourTwo.xyz, ...);`

The start and end points we have defined are `_Colour.xyz` and `_ColourTwo.xyz`. As a result, `lerp` will return a colour that is linearly interpolated between these two points.

`(_SinTime.w / 2.0f + 0.5f)`

Finally, we have our definition of progress. As per the definition on [the Unity built-in shader variables reference page](https://docs.unity3d.com/462/Documentation/Manual/SL-BuiltinValues.html), `_SinTime` is a `float4` that contains the below values:

- `x`: sin(t / 8),
- `y`: sin(t / 4),
- `z`: sin(t / 2),
- `w`: sin(t).

As we just want the sine of time itself, we access the `w` component to get a value for the sine of time between -1.0 and 1.0. For linear interpolation, we require a value in the range of 0.0 to 1.0, so to finish calculating our progress for `lerp`, we simply divide by 2.0 and then add 0.5 to reduce the range to -0.5 to 0.5 and then offset that range to 0.0 to 1.0.

Now if you go back to Unity and ensure both colour values on the material properties for the material are different and then enter play mode, you should see something like this:

![An image showing a cool animation](Tutorial/Image/1.gif)

If you do not see this, then feel free to grab an exec who can help you figure out why the shader is not doing what you expect.

**NOTE:** We use play mode here specifically since the scene view framerate is somewhere between 0-1fps when the scene view is not actively being interacted with, so for previewing shader animations, play mode is recommended.

**NOTE(2):** Generally for animating shaders, this sort of approach is not recommended, as in Unity's built-in animation system you can reference material properties directly, and animate them over time by creating standard Unity animations. This lab is more for showing an example of the sort of stuff you *can* do only with shaders, rather than being an example of a good use for shaders, although this isn't exactly a bad use for shaders, rather it is more a pointless use since existing Unity functionality can do the same thing.

## 3. Committing changes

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

You are now ready to proceed to the [next lab](../6_Dissolve/lab.md).