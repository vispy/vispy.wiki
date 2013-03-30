# Techniques to perform anti aliasing 

Anti aliasing is a collective name for techniques that undo or prevent aliasing, i.e. jagged edges. To create visually appealing graphics, anti aliasing is crucial, in particular for creating publication quality graphics. 

The antigrain geometry library (agg) can be considered the gold standard in this respect. It is the recommended backend in Matplotlib. But it is software; we're interested in techniques that can be applied on the GPU.

This document tries to give an overview of available techniques to perform anti aliasing, and to describe their advantages and disadvantages. 


### Multisample antialiasing (MSAA)

[MSAA](http://en.wikipedia.org/wiki/Multisample_anti-aliasing) is the common method to perform anti-aliasing in video games. In entails calculating multiple samples per fragment that are combined right before they enter the fragment-shader stage. Therefore, it does not apply anti-aliasing on your custom shader output.

This is trick that most hardward vendors provide. Not something that we can implement ourselves. To enable it we should enable GL_MULTISAMPLE, and need to "turn it on" when the OpenGL context is created.

This techniques applies to polygons only, and is considered to be quite expensive. 


### Full screen anti-aliasing (FSAA)

This is the name for a collection of techniques that perform the anti-aliasing as a post-processing step on the fragment data. It means that all geometry in the scene can be drawn without caring about aliasing, as the resulting image will be processed as a whole.

I personally like the idea of performing the anti-aliasing in one well-defined step. Otherwise you have to take care of antialiasing for each kind of objects that you use. Lines may need GL_LINE_SMOOTH, for polygons you need MSAA, etc. 


### Supersampling antialiasing (SSAA)

This technique is the simplest of them all; you simply render your scene at X times the screen resolution and then downsample it right before blitting it to the screen. The results can be really good, but performance-wise this is a very expensive technique.

I think something like this can be of use, for instance for creating high resolutions screenshots.


### Fast approximate antialiasing (FXAA)

[FXAA](http://developer.download.nvidia.com/assets/gamedev/files/sdk/11/FXAA_WhitePaper.pdf) is a technique that detects sharp edges and then blurs these. Jeff Atwood was very [enthusiastic about it](http://www.codinghorror.com/blog/2011/12/fast-approximate-anti-aliasing-fxaa.html). It claims to produce similar results as MSAA, but at a much lower cost.

Although, this is indeed a very cheap technique (and easy to implement with a single post-processing pass), the results on the kind of graphics that we're interested in are awful.

