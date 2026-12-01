# Lab 3 - Applying a texture

This lab will modify the shader from [Lab Two](../2_UnlitColour/lab.md) to add a texture to the shader.

## 1. Adding support for the texture to the shader

To start with, similarly to adding a colour parameter, we need to add a property to the shader to tell Unity that we want a texture as a material property for the shader:

```shaderlab
Properties
{
    _MainTex("Texture", 2D) = "white" {}
    _Colour("Colour", Color) = (1, 1, 1, 1)
}
```

The main differences between a texture and a colour here is that we specify it as `2D`, as we wish to use a 2D texture (3D textures are a thing, but out of the scope of this lab. If interested, look into tone-mapping as a use of 3D textures). And since we specify it as 2D, the default value differs, as we now specify it as `"white"`, which from the shader's point of view is the same as if it were handed a 1x1 pixel texture that contains a singular white pixel.

**NOTE:** The name `_MainTex` is used here as it is a mostly-standard name to use for the main colour texture of a shader, so if you were to swap this shader out for one of Unity's built-in shaders, the chosen texture would automatically carry over to a matching texture parameter on the new shader.

Next, we need to add this texture as a variable within the shader. In the same place as `_Colour` was defined, add:

```shaderlab
CGINCLUDE

...

// Properties
sampler2D _MainTex; // NEW
float4 _Colour;

ENDCG
```

Now our shader has support to take in a texture parameter.

## 2. Passing in UV co-ordinates to the shader

The next question to answer is how do we map this texture to our model?

Most 3D models (the sphere included), have what is called a "UV co-ordinate" for each vertex on the mesh. Each of these co-ordinates are (usually) a 2D point that specifies where on a given texture that vertex is. UV co-ordinates are defined in the range (0,1) in both axis, meaning that they are independent from the resolution of the texture, hence why the texture in the shader is called a `sampler2D`, as we are not directly accessing the pixels of the texture, but sampling the colour at a given point on the texture.

To pass in these UV co-ordinates we need to modify our vertex structs as shown below:

```shaderlab
CGINCLUDE

...

// These are our structs that store the vertex data
struct v2f
{
    float4 position : SV_POSITION;
    float2 texcoord : TEXCOORD0; // NEW
};
struct appdata
{
    float4 vertex : POSITION;
    float2 texcoord : TEXCOORD0; // NEW
};

...

ENDCG
```

As before, we declare the UV co-ordinates as `float2`s since they are 2D points, and give them the semantic `TEXCOORD0` to tell Unity to pass in the first set of UV co-ordinates the model has, if they exist.

The name `texcoord` is another generally standard name. Using it here has no benefit beyond giving you extra brownie points for following standard practice.

**NOTE:** When writing more advanced shaders, if you need to add in information to the output struct that does not have a matching semantic, if it is a `float(1-4)`, you can pass it out of the vertex function in the `v2f` struct as a `TEXCOORD1` or `TEXCOORD2` or so on, if those fields are not being used.

## 3. Texture mapping

Thankfully for us, Unity provides a simple method to make texture mapping easy.

Just add this code to the `vertex` and `fragment` functions:

```shaderlab
CGPROGRAM
v2f vert(appdata v)
{
    // Declare output
    v2f output;

    // Pass in values
    output.position = UnityObjectToClipPos(v.vertex);
    output.texcoord = v.texcoord; // NEW

    // Return output
    return output;
}

// This is our fragment function
// The fragment function is run once for each pixel on the screen that our mesh is being rendered to
float4 frag (v2f input) : SV_Target
{
    // Declare output
    float4 output = _Colour;

    // Apply texture
    output.xyz *= tex2D(_MainTex, input.texcoord.xy).xyz; // NEW

    // Return output
    return output;
}

ENDCG
```

The piece of code in the `vertex` function simply passes the UV co-ordinate through to the fragment stage, as we do not need to modify them at all.

Then in the `fragment` function, we call `tex2D()`, which is a built-in method that samples the given texture at the given point. We specify `.xyz` on the call and on `output`, as we do not want any transparency from the texture since we are rendering opaque.

4. Adding a texture in Unity

Going back to Unity, you should now see that the sphere has not changed at all, but the material properties now look like this:

![An image showing the new material properties](Tutorial/Image/1.webp)

At this point, you can either drag a texture from the `Textures` folder onto the `None (Texture)` part of the material property, or you can click on that part and select a texture. For this lab two textures are provided; `GroveGameArt` and `Kronkle`. You are welcome to use your own textures if you wish, but for this lab `GroveGameArt` will be used.

With the texture set, the scene should now look like this:

![An image showing a textured sphere](Tutorial/Image/2.webp)

Congratulations! You now have a shader that can map a texture onto an object!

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

You are now ready to proceed to the [next lab](../4_Lighting/lab.md).