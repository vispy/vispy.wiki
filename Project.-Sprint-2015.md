## Organization

* From Tuesday 24 March (9h30) to Friday 27 March (19h)
* Collège de France, 11 Place Marcelin Berthelot, 75005 Paris
* Room 7
* Do we need official invitation to be able to enter the building (vigie pirate renforcé) ?
    * No, just show your bags to the vigils

## Participants

* Cyrille Rossant
* Nicolas Rougier 
* Eric Larson
* Luke Campagnola
* Almar Klein
* Irwin Zaid
* Max Hunter

## Things to do

### Bug fix

* Fix performances (Issue #628)
* Memory consumption (Issue #724)

### Visuals

* Collections
* Axes, ticks, labels, grids visuals
* Fast batch rendering of text (multiple labels)
* High-quality, batchable lines and [paths](http://matplotlib.org/users/path_tutorial.html) visuals (including Bézier curves and polygons)
* More visuals

### Scene

* API
* Implementation
* Performance

### Plotting

* vispy.plot
* Improve mpl_plot backend (need paths, axes, ticks, labels, grids)

### Website, gallery, documentation

* Reorganize/clean up/improve all the examples
* New website and gallery (inspired by glumpy), + possible blog & RSS feed
* Improve the documentation

## Who will do what?

* CR: glumpy => VisPy (collections, axis)
* NR: glumpy => VisPy (collections, axis)
* EL: Raw trace plotting and mesh plotting (e.g., https://github.com/mne-tools/mne-python/issues/975)
* LC: Scene graph
* AK: Scene graph, plot, maybe glplus if there is time.
* IZ: GPGPU, CUDA, DyND
* MH: OSX Multitouch support
