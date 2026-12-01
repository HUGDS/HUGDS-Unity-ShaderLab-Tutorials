# Lab 6 - Dissolve Effect

This lab will modify the shader from [Lab Five](../5_Animation/lab.md) to replace the animation with a dissolve effect, that can be swept through via modifying a material property.

## 1. Prepping the shader

First we need to prepare our shader properties for the dissolve effect. To do this, firstly remove the `_ColourTwo` property, its definition and then replace passing `_Colour` in the fragment shader to what is shown below, which is the same as it was back in [Lab Two](../2_UnlitColour/lab.md):

```shaderlab
float4 frag (v2f input) : SV_Target
{
    ...

    // Declare output
    float4 output = _Colour;

    ...
}
```

Now we need to add in a new material property called `_Alpha`. This property will exist between the range 0.0 to 1.0 and will be a `float`. Firstly add the property in the properties section:

```shaderlab
// This defines the name of our shader
Shader "MyShaders/MyShader"
{
    // These are the parameters that will show up in the material properties
    Properties
    {
        _MainTex("Texture", 2D) = "white" {}
        _Colour("Colour", Color) = (1, 1, 1, 1)
        _Alpha("Alpha", Range(0, 1.01)) = 0.0 // NEW
    }

    ...
}
```

then the definition:

```shaderlab
CGINCLUDE

...

// Properties
sampler2D _MainTex;
float4 _Colour;
float _Alpha;

ENDCG
```

Now to finish off prepping the shader, we need to inform Unity that this shader is going to have transparency. Change the metadata within the subshader to be as shown below:

```shaderlab
SubShader
{
    // The tags for this subshader
    Tags
    {
        "RenderType" = "Transparent" // NEW
        "RenderQueue" = "AlphaTest" // NEW
    }
    
    // Standard settings for a transparent-cutout shader
    Cull Back
    AlphaTest Greater [_Alpha] // NEW
    LOD 200

    // This keyword tells unity that this section until "ENDCG" is actual code and not configuration
    CGINCLUDE

    ...
}
```

If you would like more information on what exactly each of these values do, refer to the Unity documentation, or prior labs where these sections were discussed in more detail.

At this point, our shader is ready for the effect to be implemented, all we need now is to swap out the old texture with a new noise texture.

## 2. Replacing the texture

To swap the texture, simply go back to Unity and select the texture in the material property, then select `noise` as shown in the image below:

![An image showing the texture being swapped](Tutorial/Image/1.webp)

## 3. Creating the effect

To finish off this shader effect, remove the old texture sampling code and replace it with the code shown below:

```shaderlab
float4 frag (v2f input) : SV_Target
{
    ...

    // Apply lighting
    output.xyz *= diffuse + shl;

    // Use texture as alpha
    output.w = tex2D(_MainTex, input.texcoord).x; // NEW

    // Clip
    clip(output.w - _Alpha); // NEW

    // Return output
    return output;
}
```

Firstly, we now sample only the `x` value of the texture, which is effectively only sampling the red channel, which for a greyscale texture is the same as simply sampling the intensity of it.

Then that value is stored as the `w` component or alpha component of our output colour.

Finally, `clip` is called. This is a special Unity function that discards rendering this fragment given that the result is less than zero, hence why we are taking in the output alpha and subtracting our alpha value.

Now if you go back to Unity and mess with the `Alpha` property on the material, you should see an effect similar to this:

![An image of the effect working](Tutorial/Image/2.gif)

If you do not see this effect, feel free to call over an exec who can help troubleshoot the problem. If you do see it, then congrats! You've successfully finished this series of labs on working with ShaderLab in Unity. These labs only scrape the surface of what you can do with shaders in Unity, so if you want to dive deeper into ShaderLab we'd recommend above all else just coming up with ideas for shader effects that you want to make (for example: a shader that generates a tile pattern, a shader that renders semi-transparent only when another object draws over it (stencil buffer), etc) and then just going ahead and having a try at making them, there's no shame in trying and failing! As well as this, one really useful resource for learning ShaderLab is CatLikeCoding's tutorials, of which we recommend these two:

- [Rendering](https://catlikecoding.com/unity/tutorials/rendering/),
- [Advanced Rendering](https://catlikecoding.com/unity/tutorials/advanced-rendering/).

## 4. Committing changes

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