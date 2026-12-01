# Lab 2 - Creating an unlit shader

This lab will go through the process of creating a simple unlit shader with a single colour input.

## 1. Creating a new material

Before making our shader, we should make a material, which will then use our shader to render the sphere in the scene.

Start by right-clicking in the 'Project' view within the 'Assets directory and selecting `Create` &rarr; `Material`:

![An image showing a new material being created](Tutorial/Image/0.webp)

Feel free to right click on the new material and select `Rename` to give it an appropriate name. For the duration of these labs, the material will be called 'MyMaterial'.

Now drag the material from the 'Project' view into the sphere within the 'Scene' view. You should see the sphere become lighter in shade from the new material, and if you select the sphere in the 'Hierarchy' you should see that in the inspector at the bottom the sphere has a component called 'MyMaterial'.

![An image of the material on the sphere](Tutorial/Image/1.webp)

Click on the small triangular arrow on the material component to show the material properties.

![An image of material properties](Tutorial/Image/6.webp)

The material properties is a list of settings that are defined in the shader itself (which will be explained later in this lab), that the shader will use as the inputs to configure how the rendered output looks.

## 2. Creating a new shader

To make our new shader, open Visual Studio Code from the start menu and select `File` &rarr; `Open Folder` and navigate to your workspace folder, then this project's folder, then 'ShaderLab', then 'Assets' and select `Open`.

With this now open in Visual Studio Code, click on the `New File` icon.

![An image of the new file icon](Tutorial/Image/2.webp)

Now name the file `MyShader.shader`. You are welcome to give the file a different name, as long as it retains the `.shader` extension.

Now paste this basic shader code into the newly created file and press `ctrl + s` to save it:

```shaderlab
// This defines the name of our shader
Shader "MyShaders/MyShader"
{
    // These are the parameters that will show up in the material properties
    Properties
    {

    }

    // The one and only subshader of this shader
    // One shader may contain multiple subshaders
    SubShader
    {
        // The tags for this subshader
        Tags
        {
            "RenderType" = "Opaque" // This material is not transparent
        }

        // Standard settings for an opaque shader to render correctly
        LOD 200
        ZWrite On
        ZTest LEqual

        // This keyword tells unity that this section until "ENDCG" is actual code and not configuration
        CGINCLUDE

        // Define what our vertex function and fragment functions are
        #pragma vertex vert
        #pragma fragment frag

        // Include the standard Unity shader functions
        #include "UnityCG.cginc"

        // These are our structs that store the vertex data
        struct v2f
        {
            float4 position : SV_POSITION;
        };
        struct appdata
        {
            float4 vertex : POSITION;
        };

        ENDCG

        // Each subshader may have one or more passes that are applied sequentially
        Pass
        {
            // This keyword tells unity that this section until "ENDCG" is actual code and not configuration
            CGPROGRAM

            // This is our vertex function
            // The vertex function is run for every vertex on the model
            v2f vert(appdata v)
            {
                // Declare output
                v2f output;

                // Pass in values
                output.position = UnityObjectToClipPos(v.vertex);

                // Return output
                return output;
            }

            // This is our fragment function
            // The fragment function is run once for each pixel on the screen that our mesh is being rendered to
            float4 frag (v2f input) : SV_Target
            {
                // Declare output
                float4 output = (1, 1, 1, 1);

                // Return output
                return output;
            }

            ENDCG
        }

        // Use Unity's built-in shader's shadow sending pass
        UsePass "Legacy Shaders/VertexLit/SHADOWCASTER"
    }

    // What shader to use given that this shader cannot run on the current hardware
    Fallback "Diffuse"
}
```

This shader simply draws every pixel of the mesh as completely white. Please take some time to read through the shader's comments and attempt to understand what each section does. Don't worry too much if you don't understand it all yet, later in this lab there will be a proper explanation of each section of the shader.

### 2.1. Recommended Visual Studio Code extensions for ShaderLab

By default, Visual Studio Code does not ship with syntax highlighting for ShaderLab code.

As of writing this code, there does not exist a good, free extension that supports consistent code suggestions for ShaderLab, but there does exist a few extensions for syntax highlighting, which can help greatly with making the code easier to view on the eyes.

![An image showing recommended extensions](Tutorial/Image/5.webp)

We recommend these two extensions, which provide syntax highlighting and very simple formatting for ShaderLab in Visual Studio Code.

There does also exist `Omni Shader Tools for Unity`, which has a free version. However, it will prompt you to upgrade to its paid tier every time you use almost any hotkey, which is why it is not recommended, even though it does support code completion and showing function documentation in the editor.

## 3. Applying the shader to the material

Return to Unity and select the sphere from the 'Hierarchy', then on the 'Material' component, select the selection box next to 'Shader' and select `MyShaders/MyShader`.

![An image showing shader selection](Tutorial/Image/3.webp)

The sphere should now be completely white, as that is what our shader is programmed to do. Also note that the material properties is now nearly empty.

![An image showing the blank sphere](Tutorial/Image/4.webp)

## 4. Adding a colour setting

### 4.1. Creating the property

Return to Visual Studio Code. Under 'Properties' at the top of the shader add the following line of code within the squiggly brackets:

```shaderlab
// This defines the name of our shader
Shader "MyShaders/MyShader"
{
    // These are the parameters that will show up in the material properties
    Properties
    {
        _Colour("Colour", Color) = (1, 1, 1, 1) // Colour property
    }

    ...
}
```

Remember that material properties section mentioned earlier in the lab? This properties section is what defines the settings available to configure in that section.

![An image of the code](Tutorial/Image/7.webp)

Each entry in the shader's properties defines a:

- Variable Name (`_Colour`): This is what is used within the shader to identify this variable,
- Property Name (`"Colour"`): This is what is shown within the material properties as the name of this property,
- Property Type (`..., Color)`): This is what defines the type for the material property, Unity has a complete list of all supported types [here](https://docs.unity3d.com/2023.2/Documentation/Manual/SL-Properties.html) under the `Material property declaration syntax by type` section,
- Default Value (`... = (1, 1, 1, 1)`): This is the default value of this property when this property is first initialised, as can be seen in the material properties view, this maps to white, as each value here represents a member of an RGBA colour, in the ranges 0.0 to 1.0 with 1.0 for the alpha channel mapping to being fully opaque.

This makes the mapping between shader properties and material properties quite simple, as except for the variable name, which is not used within the material properties, all other parts of the declaration have a 1:1 representation within the material properties.

### 4.2. Attempting to use the variable within the shader

Next let's attempt to use this new variable within the shader. To do this navigate to the line containing `float4 frag (v2f input) : SV_Target`.

To use our new `_Colour` property all we *should* need to do is replace the line:

```shaderlab
float4 frag (v2f input) : SV_Target
{
    // Declare output
    float4 output = (1, 1, 1, 1);

    ...
}
```

with:

```shaderlab
float4 frag (v2f input) : SV_Target
{
    // Declare output
    float4 output = _Colour;
    
    ...
}
```

Now let's go back to Unity and fingers crossed the shader should work (spoilers: It won't).

![An image showing it not working](Tutorial/Image/8.webp)

Oh no! It didn't work! Let's take a read of the error `undeclared identifier '_Colour'`. Well we defined that in the properties of the shader didn't we? The answer to this is yes but actually no. Whilst the properties section of the shader defines a list of material properties, it does not provide a proper definition of these properties other than what name the variable should be. We need to define this ourselves.

### 4.3. Attempting to use the variable within the shader (part two)

Before doing anything else, it is recommended to clear this error from the console before making shader changes, as when recompiling the shader after changes, Unity sometimes doesn't clear old errors, and so attempting to figure out what the current problem is whilst old errors are showing is not recommended.

Now with the error cleared, return to Visual Studio Code and add the following line below the definition of `struct appdata`:

```shaderlab
SubShader
{
    ...

    // This keyword tells unity that this section until "ENDCG" is actual code and not configuration
    CGINCLUDE

    // Define what our vertex function and fragment functions are
    #pragma vertex vert
    #pragma fragment frag

    // Include the standard Unity shader functions
    #include "UnityCG.cginc"

    // These are our structs that store the vertex data
    struct v2f
    {
        float4 position : SV_POSITION;
    };
    struct appdata
    {
        float4 vertex : POSITION;
    };

    // Properties
    float4 _Colour; // NEW

    ENDCG

    ...
}
```

This `CGINCLUDE` section of the shader defines some code that is defined for and can be referenced by any `CGPROGRAM` sections within the shader. Generally, these sections are used to define pieces of data that are going to be used throughout the other sections of the shader to avoid repeating their definition multiple times in the shader.

As for `float4 _Colour`, Unity will handle mapping the material property to this value automatically. If you are familiar with GLSL, then a `float4` is identical to a `vec4`. If you are not familiar with GLSL, then a `float4` is identical to a `vec4`, as in it is a vector containing an `x`, `y`, `z,` and `w` component, with each of them being a floating point value.

**NOTE:** If you provide a type that Unity cannot map automatically, it will not create a shader compiler error, but instead will result in the value being its default value (as an example if `_Colour` was defined as a `float` here, it would simply receive the value 0.0).

**Note (2):** Unlike GLSL which only has the `vec` types, ShaderLab contains a few definitions for vectors based on their precision, there are:
- `float`, `float2`, `float3`, `float4`: Where each value is represented as a 32-bit floating point value,
- `half`, `half2`, `half3`, `half4`: Where each value is represented as a 16-bit floating point value,
- `fixed`, `fixed2`, `fixed3`, `fixed4`: Where each value is represented as a 12-bit fixed point number (only reasonably accurate in range (-1.0, 1.0)).

In 9/10 cases, simply use the `float` set of vectors.

### 4.4. Messing with material properties

Now, go back to Unity. The sphere should no longer be bright pink. Now, you can click on the little white box on the `Colour` property of the shader to pop up this little widget:

![An image showing the colour widget](Tutorial/Image/9.webp)

Feel free to set the colour to whatever you like, for the sake of this lab and the future labs, the colour `1EA2D7` with an alpha of `255` will be used.

As you are messing with the colour on the material property, you should see the colour of the sphere changing in real time.

## 5. Committing changes

To commit your changes, open up a command prompt within the directory of your project similar to the end of section one of [Lab One](../1_Fork/lab.md)