For linux, if provide two svgs (base and badge), then save as single svg. If either is non-svg, then have to do the raster method and not save a final svg.

For non-linux, the svg's have to be scaled then each is rastered.

For linux allow helper to see what all iconsets are installed (return list of names).

Allow dropping of icns on osx, should reverse icoutils it.

Allowing dropping of ico, should extract files from within it, take the highest quality ones.


### Usage
So when I want to use as an API from Profilist or something I can simply go:

```
function getsc() {
	var XPIScope = Cu.import('resource://gre/modules/addons/XPIProvider.jsm');
	return XPIScope.XPIProvider.bootstrapScopes['Icon-Container-Generator@jetpack'];
}


getsc().ICGenWorker.postMessage(['makeIconContainer', 'ICO', 'container1', OS.Constants.Path.desktopDir, [OS.Path.join(OS.Constants.Path.desktopDir, 'disk.png')], [16, 32, 48,64, 256]]);
```