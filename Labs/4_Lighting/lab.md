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

Before we can start calculating any lighting, we need to add a normal vector to our vertex data.

To do this, first modify the vertex structs as shown below:

```shaderlab
CGINCLUDE

...

// These are our structs that store the vertex data
struct v2f
{
    float4 position : SV_POSITION;
    float3 normal : NORMAL; // NEW
    float2 texcoord : TEXCOORD0;
};
struct appdata
{
    float4 vertex : POSITION;
    float3 normal : NORMAL; // NEW
    float2 texcoord : TEXCOORD0;
};

...

ENDCG
```

As the normal vector is a 3D point, we are passing it as a `float3`.

And don't forget to pass the `normal` value to the fragment shader via the vertex shader:

```shaderlab
v2f vert(appdata v)
{
    // Declare output
    v2f output;

    // Pass in values
    output.position = UnityObjectToClipPos(v.vertex);
    output.normal = normalize(v.normal); // NEW
    output.texcoord = v.texcoord;

    // Return output
    return output;
}
```

The `normalize` function here simply takes in a vector (our normal vector here) and scales it so that the magnitude of the vector is 1.0, which is referred to as the vector being 'normalized'.

## 4. Telling Unity that we want to do lighting

Remember those tags from the earlier labs? And the `#include`? Just like how we needed to tell Unity that our shader was opaque and that we wanted access to its builtin functions, we need to tell Unity that our shader will use lighting and will require Unity's builtin lighting data.

To do this we first need to add the correct tag to our `Pass`:

```shaderlab
Pass
{
    Tags
    {
        "LightMode"="ForwardBase"
    }

    ...
}
```

We are adding this tag to the `Pass` rather than the `SubShader` here as there may be cases where we have another pass in the same `SubShader` that does not require lighting, and so getting into the habit of placing this tag within the `Pass` is another good habit to get into.

Next we need to add the `#include` for Unity to provide us with lighting functions:

```shaderlab
CGINCLUDE

...

// Include the standard Unity shader functions
#include "UnityCG.cginc"
#include "Lighting.cginc" // NEW

...

ENDCG
```

Now go back to Unity and make sure the shader still compiles. If the shader compiles, then good! You're ready to start calculating basic Phong lighting. If it does not compile, then feel free to call an exec over, who can help you figure out what the issue is.

## 5. Calculating Phong lighting

Now here's the fun part, we get to do some lighting maths.

Firstly, let's calculate the ambient lighting. We could effectively hardcode the ambient lighting for the shader by declaring a `float3` and just using that, but thankfully for us Unity provides a few builtin methods to fetch an ambient light colour that is based on the lighting conditions for the current object:

```shaderlab
float4 frag (v2f input) : SV_Target
{
    // Read light probes
    float3 worldNormal = mul((float3x3)UNITY_MATRIX_IT_MV, input.normal);
    float3 shl = ShadeSH9(float4(normalize(worldNormal),1));
    
    ...
}
```

The below code first takes the normal vector that we passed through to the fragment shader and translates it to world space, if you are unsure of what world space is, don't worry about it too much, beyond this it is not relevant. Then that normal vector is passed into Unity's `ShadeSH9` function, which returns to us an ambient colour for this object.

Next, we can calculate diffuse lighting. To do this we can add the following line:

```shaderlab
float4 frag (v2f input) : SV_Target
{
    // Read light probes
    float3 worldNormal = mul((float3x3)UNITY_MATRIX_IT_MV, input.normal);
    float3 shl = ShadeSH9(float4(normalize(worldNormal),1));

    // Calculate diffuse
    float3 diffuse = saturate(_LightColor0.xyz * (dot(_WorldSpaceLightPos0.xyz, input.normal))) * (1 - _WorldSpaceLightPos0.w); // NEW

    ...
}
```

Let's split this new line of code into chunks to make it more understandable.

`dot(_WorldSpaceLightPos0.xyz, input.normal)`

Firstly we calculate the dot product between the 3D direction of the light and the normal vector of a given point on our sphere to calculate the lighting intensity as a value between -1.0 to 1.0. The reason we are using a variable called `_WorldSpaceLightPos0` to fetch a direction is because Unity uses this variable to pack in either the first directional light, or the first point light (a light with a position) component if there is no directional light. How we differ between which this is will be described later.

`float3 diffuse = saturate(_LightColor0.xyz * (dot(...)))`

Next we multiply the lighting intensity, which nets us a vector containing a light colour scaled by intensity. In this same stroke, we also wrap this in `saturate` which is identical to `clamp(x, 0.0, 1.0)`. If you do not know what `clamp` is, then to put it simply, given an input value `x`, it caps `x` to be between the minimum and maximum given values (for `saturate` these are always 0.0 and 1.0). `saturate` simply exists as a shorthand for this specific use of `clamp`, as in shader programming, ensuring a value is within the range 0.0 to 1.0 is a very common operation.

`float3 diffuse = saturate(...) * (1 - _WorldSpaceLightPos0.w);`

This final step here ensures that this diffuse lighting value is only used if the light is a directional light, as according to [the Unity Built-in shader variables reference page](https://docs.unity3d.com/6000.1/Documentation/Manual/SL-UnityShaderVariables.html), the `w` component of `_WorldSpaceLightPos0` is set to 0.0 for directional lights, so if we do 1.0 - `_WorldSpaceLightPos0` and multiply that by our calculated lighting, we can have the diffuse either contain all 0.0 or our lighting value without branching.

Now to finish off our lighting, let's apply it to the output colour:

```shaderlab
float4 frag (v2f input) : SV_Target
{
    // Read light probes
    float3 worldNormal = mul((float3x3)UNITY_MATRIX_IT_MV, input.normal);
    float3 shl = ShadeSH9(float4(normalize(worldNormal),1));

    // Calculate diffuse
    float3 diffuse = saturate(_LightColor0.xyz * (dot(_WorldSpaceLightPos0.xyz, input.normal))) * (1 - _WorldSpaceLightPos0.w);

    // Declare output
    float4 output = _Colour;

    // Apply texture
    output.xyz *= tex2D(_MainTex, input.texcoord.xy).xyz;

    // Apply lighting
    output.xyz *= diffuse + shl; // NEW

    // Return output
    return output;
}
```

Now if you return to Unity you should see something like this:

![An image showing correct directional lighting](Tutorial/Image/3.webp)

If the shader does not compile, or you cannot see the lighting, feel free to grab an exec who can aid you in solving this problem.

Assuming all works as expected, congrats! You now have a textured shader that can handle very basic lighting.

## 6. Committing changes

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

You are now ready to proceed to the [next lab](../5_Animation/lab.md).