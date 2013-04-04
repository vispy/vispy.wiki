# Techniques to perform antialiasing 

Antialiasing is a collective name for techniques that undo or prevent aliasing, i.e. jagged edges. To create visually appealing graphics, antialiasing is crucial, in particular for creating publication quality graphics. 

The antigrain geometry library (agg) can be considered the gold standard in this respect. It is the recommended backend in Matplotlib. But it is software; we're interested in techniques that can be applied on the GPU.

This document tries to give an overview of available techniques to perform antialiasing, and to describe their advantages and disadvantages. 


### GLAGG

Nicolas has a [repository](https://github.com/rougier/gl-agg) in which he collects several demos and experiments to produce agg quality rendering of 2D geometry in OpenGL.

The results look really good, and it shows that OpenGL can produce publication quality rendering for 2D plotting. However, I wonder how well this scales up to 3D, depth-buffering and transparency, and very large datasets.
  

### GL_LINE_SMOOTH

When drawing lines, you can glEnable GL_LINE_SMOOTH to create antialiased lines. The exact appearance and quality of the rendering can differ between video card and drivers.


### Multisample antialiasing (MSAA)

[MSAA](http://en.wikipedia.org/wiki/Multisample_anti-aliasing) is the common method to perform anti-aliasing in video games. In entails calculating multiple samples per fragment that are combined right before they enter the fragment-shader stage. Therefore, it does not apply anti-aliasing on your custom shader output.

This is trick that most hardward vendors provide. Not something that we can implement ourselves. To enable it we should enable GL_MULTISAMPLE, and need to "turn it on" when the OpenGL context is created.

This techniques applies to polygons only, and is considered to be quite expensive. 


### Full screen anti-aliasing (FSAA)

This is the name for a collection of techniques that perform the anti-aliasing as a post-processing step on the fragment data. It means that all geometry in the scene can be drawn without caring about aliasing, as the resulting image will be processed as a whole.

I personally like the idea of performing the anti-aliasing in one well-defined step. Otherwise you have to take care of antialiasing for each kind of objects that you use. Lines may need GL_LINE_SMOOTH, for polygons you need MSAA, etc. 

One concern with not-antialiasing lines is you would not be able to have non-integer line widths. Perhaps this is acceptable, perhaps not. Techniques that work well with content that is already antialiased would therefore make us more flexible.

Except for SSAA, the techniques mentioned below work on the raw pixel data in the eventual resolution. In other words, the aliasing has already taken place. In effect, these methods try to reconstruct the underlying structure of the image and use it to create an antialiased image from the raw data. This means that such techniques are theoretically limited in what the can do. However, they can be pretty smart and produce results that can be as good as other antialiasing techniques. 

I list a couple techniques below, but there are much more. These are the most well-known ones. For a more complete overview see the SMAA paper.


### Supersampling antialiasing (SSAA)

This technique is the simplest of them all; you simply render your scene at X times the screen resolution and then downsample it right before blitting it to the screen. The results can be really good, but performance-wise this is a very expensive technique.

This is the only fsaa technique listed here that performs true *anti* aliasing. It should therefore realize the best results, and can be used as a golden standard.
I think something like this can be of use, for instance for creating high resolutions screenshots.

![SSAA test](https://dl.dropbox.com/u/1463853/images/fxaa_demo_ssaa3.png)


### Fast approximate antialiasing (FXAA)

[FXAA](http://developer.download.nvidia.com/assets/gamedev/files/sdk/11/FXAA_WhitePaper.pdf) is a technique that detects sharp edges and then blurs these. Jeff Atwood was very [enthusiastic about it](http://www.codinghorror.com/blog/2011/12/fast-approximate-anti-aliasing-fxaa.html). It claims to produce similar results as MSAA, but at a much lower cost.

The code is available, but you kind of have to look for it. I was only able to find version 3.11 (and earlier). It can be seen in the image below that it cannot handle thin lines well. This is supposed to be "fixed" in a later version (which I cannot get my hands on). However, the result is so bad that I suspect that I am also not using the code correctly.

![FXAA test](https://dl.dropbox.com/u/1463853/images/fxaa_demo_fxaa.png)


### Enhanced subpixel morphological antialiasing (SMAA)

[SMAA](http://www.iryoku.com/smaa/) is a technique that (like FXAA) works on the raw image that is of the same resolution as the screen. It goes much further than FXAA and analyses the underlying shape of the edges. According to the paper, it takes all problems into account in a modular way. The video is quite impressive. Especially the part where they show rotating grids gives me hope in this technique.

The technique involves multiple passes and can be configured in several ways. So yo use it requires a little more reading-up then FXAA does. But the source code is freely available. The technique is a little more involved since it requires 3 render passes and some multi-texturing with pre-computed textures which are used as look-up tables. 

I think I've got it working, see the image below. I am a bit disappointed in the results. The bad quality might be because SMAA was made for games, not for high contrast line images such as these. 

![SMAA test](https://dl.dropbox.com/u/1463853/images/fxaa_demo_smaa.png)


### Marching squares inspired antialiasing

Marching squares (or marching cubes, in 3D) is a technique to detect the contour of an object from image data. It is quite good in estimating the shape of the object by analyzing the relation of the pixel values.

I tried to use a similar technique to estimate the shape of the edge and then use that information to blur the edge in a smart way. The results are not optimal; the lines get a little wobbly. The problem is how to smooth the information of the direction/shape of an edge.

![MCAA test](https://dl.dropbox.com/u/1463853/images/fxaa_demo_mcaa.png)


### Directionally localized antialiasing (DLAA)

The key idea of [DLAA](http://and.intercon.ru/releases/talks/dlaagdc2011/slides/) is to find the direction of an edge, and blur in that direction.

![DLAA test](https://dl.dropbox.com/u/1463853/images/fxaa_demo_dlaa.png)


## Normal filter antialiasing (NFAA)

Here too, [NFAA](http://www.gamedev.net/topic/580517-nfaa---a-post-process-anti-aliasing-filter-results-implementation-details/) calculates the gradient, then the normal to it, and smooth in its direction.

![NFAA test](https://dl.dropbox.com/u/1463853/images/fxaa_demo_nfaa.png)


## Directional diffusion antialiasing (DDAA)

Thinking that the idea of the above two approaches makes a lot of sense, I set out on improving on them. A key problem in their methods is that the derivative kernels used in determining the gradient are not rotationally invariant *at all*. With some extra diffusion of the gradient field and a few other tweaks, I was able to get the result shown in the image below.

![NFAA test](https://dl.dropbox.com/u/1463853/images/fxaa_demo_nfaa.png)
