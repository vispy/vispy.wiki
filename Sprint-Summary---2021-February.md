# VisPy Expert Virtual Sprint - Feb 25-26, 2021

## Participants

* David Hoese (@djhoese)
* Almar Klein (@almarklein)
* Talley Lambert (@tlambert03)
* Eric Larson (@larsoner)
* Kai Muehlbauer (@kmuehlbauer)
* Juan Nunez-Iglesias (@jni)
* Nicolas Rougier (@rougier)
* Cyrille Rossant (@rossant)

## Day 1 - Summary

Task 1: Work on additional texture format support in the ImageVisual (djhoese, rougier, tlambert03, almarklein, kmuehlbauer)
Task 2: Ticket Review (larsoner, kmuehlbauer, rougier)
Task 3: CI Wheel Building (kmuehlbauer)

~23 issues closed. 4 PRs merged. Many more commented on.

Most time of the ImageVisual work was spent debugging precision issues causing failed tests. Trying to add additional texture formats did not lead anywhere (ex. r32ui).

## Day 2 - Summary

Task 1: Presentation by Cyrille (rossant) on datoviz and vulkan. See https://datoviz.org/
Task 2: Presentation by Almar (almarklein) on WebGPU, wgpu, wgpu-py, and pygfx.
Task 3: Discussion on the future of Python.
Task 4: Continued ImageVisual work and work on VolumeVisual (djhoese, tlambert03)

## Future of VisPy Discussion

The main points of the discussion were how could VisPy be reworked to benefit from Datoviz and/or wgpu-py. These projects focus on lower level functionality that is accessible to scientists, but VisPy's high level SceneCanvas and plotting APIs are still useful. This is especially true when the underlying graphics/visualizations are done well. The question was raised of what should VisPy development focus on in the coming years and how can this be turned into a more public Roadmap document.