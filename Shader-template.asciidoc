// IN PROGRESS
// This is what I've worked out as a template for vertex shaders. Like you don't normally see shader info organized in this way, so I figured it's a good reference. I'll try to explain the point of things in comments

//The name and path. It's how Unity will identify this particular shader
Shader "Path/Name"
{
// All properties that can be passed into this shader
	Properties
	{
// They're formatted like this:
// _VariableName("Display Name", Type) = Default Value
		_RangedNumber("Ranged Number", Range(0.0, 3.0)) = 1.5
		_MainTex("Texture", 2D) = "white" {}
		_Color("Colour", Color) = (1,1,1,1)
		_Cube("Cube Map", Cube) = "" {}
	}
//After properties, have the subshader
	SubShader
	{

//All tags are optional, often you'll have just RenderType and Queue
		Tags {

 "RenderType"="Opaque" 

}
//you can specify certain shaders to be used for certain LODs
		LOD 100
// A subshader can have multiple passes. Usually you only need one, but sometimes it's useful
// I'm not getting into surface shaders right now, but if you were, you'd use that instead of everything inside Pass
		Pass
		{
// this basically says use Cg/HLSL language for this pass
// again, there are shaders that don't use this but I focused on just this language
			CGPROGRAM
// We define the vertex and fragment functions we'll use
// "vert" and "frag" are arbitrary names, and whatever we do there will need to be defined as a function further down
			#pragma vertex vert
			#pragma fragment frag
// this imports a bunch of things that Unity provides. 
// You can actually read it if you want to understand what some of the Unity, it'll be in your Unity installation
//  under Editor/Data/CGIncludes  or you can see it online here: https://gist.github.com/hecomi/9580605
			#include "UnityCG.cginc"


//closes the CGPROGRAM
			ENDCG
		}
	}
// You can provide a fallback if for some reason this shader can't be used on this computer, it will use a different one
// You provide the same Path/Name as the other shader has at the top
	FallBack "Path/OtherName"
}
