# Lab 2 - Creating an unlit shader

This lab will go through the process of creating a simple unlit shader with a single colour input.

## 1. Creating a new material

Before making our shader, we should make a material, which will then use our shader to render the sphere in the scene.

Start by right-clicking in the 'Project' view within the 'Assets directory and selecting `Create` &rarr; `Material`:

![An image showing a new material being created](Tutorial/Image/0.webp)

Feel free to right click on the new material and select `Rename` to give it an appropriate name. For the duration of these labs, the material will be called 'MyMaterial'.

Now drag the material from the 'Project' view into the sphere within the 'Scene' view. You should see the sphere become lighter in shade from the new material, and if you select the sphere in the 'Hierarchy' you should see that in the inspector at the bottom the sphere has a component called 'MyMaterial'.

![An image of the material on the sphere](Tutorial/Image/1.webp)

Feel free to click on the arrow on the furthest left of this component to show the material properties. These will be explained later in the tutorial once we have created our shader.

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

This shader simply draws every pixel of the mesh as completely white. Please take some time to read through the shader's comments to understand what each section does.

## 3. Applying the shader to the material

Return to Unity and select the sphere from the 'Hierarchy', then on the 'Material' component, select the selection box next to 'Shader' and select `MyShaders/MyShader`.

![An image showing shader selection](Tutorial/Image/3.webp)

The sphere should now be completely white, as that is what our shader is programmed to do. Also note that the material properties is now nearly empty.

![An image showing the blank sphere](Tutorial/Image/4.webp)

## 4. Adding a colour property

Return to Visual Studio Code. Under 'Properties' at the top of the shader add the following line of code within the squiggly brackets:

```shaderlab
_Colour("Colour", Color) = (1, 1, 1, 1)
```

## 5. Committing changes