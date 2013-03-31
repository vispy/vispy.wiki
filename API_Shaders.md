Shader system API
=================

This document describes the full specification of the event system API, used to process user actions.


Overview
--------

The shader system includes both a python API and a GLSL API. Since we are targeting OpenGL 2.1, GLSL should be limited to version 120. 

In python, shaders are instances of a Shader class (or subclass) and are combined together to make programs that are instances of a ShaderProgram class (or subclass). 

Some shaders and shader programs will define uniforms or attributes which require a very specific data format. Where appropriate, subclasses of Shader or ShaderProgram should be made which include data handling functions and appropriate documetation. 

In many cases, it is desirable to configure a shader to use either a uniform or a varying attribute to represent the same input. For example, lines could be drawn with a varying color attribute if needed, or with a uniform color to reduce memory usage and improve performance. This might be best accomplished by combining multiple shaders with the use of hooks: 

Shaders may be combined together to produce customized programs. For example, a program that generates nice antialiased lines might be combined with auxiliary shaders that customize the fragment colors, vertex transformation, stippling, etc. 

This can be accomplished with the use of function hooks in the shader code. For example, the main vertex shader might look like this:

    // The main vertex shader defines a function prototype to serve as 
    // a hook for other shaders to customize. 
    vec4 global_transform(vec4);

    void main() {
        // Set the vertex position based on the output of global_transform.
        // Since this function is undefined, this shader must be linked
        // with another that provides the definition.
        gl_Position = global_transform(vec4(in_position, 1.0));
    }
    
And an auxiliary vertex shader might look like this:

    // One possible definition to be linked with the main vertex shader
    uniform mat4 transform;
    vec4 global_transform(vec4 pos) {
        return transform * pos;
    }

Shaders might also be customized by programatically generating shader code. However, this should be discouraged except where it provides clear performance (or other) benefits. 




Interface
---------


Examples
--------

### Example 1: ...

### Example 2: ...



Full specification
------------------
