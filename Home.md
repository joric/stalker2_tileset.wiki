Welcome to the stalker2_tileset wiki!

* Live demo: https://joric.github.io/stalker2_tileset
* Interactive map example (Leaflet): https://joric.github.io/stalker/
* Interactive map example (Maptalks): https://joric.github.io/stalker/index1.html
* Interactive map wiki: https://github.com/joric/maps/wiki/Stalker-2

## Tiles

This is Stalker 2 (1.0.3) PDA map in the original 65536 x 65536 resolution (4 gigapixels) in 512 x 512 px jpeg tiles.

I've uploaded it on GitHub to have an access from other projects and support the community.
It's just a little bit under 1GB allowed on GitHub Pages. I cannot use LFS storage because serving LFS files is not supported.
Usage:

```js
L.tileLayer('https://joric.github.io/stalker2_tileset/tiles/{z}/{x}/{y}.jpg', {tileSize: 512, maxNativeZoom: 7});
```

You don't need to scrape GitHub to get all the files. You can use it in a map as a tileserver or use the links below. 

## Download

You can download the entire tileset here (Google Drive, medium quality 512 px JPG tiles, full map is 65536x65536):

* [stalker2_tileset.64k.jpg.512px.zip](https://drive.google.com/uc?export=download&id=1Wh10QwyhzCdtOpP8Fjx8ZMPoXVHeqerW) (822M, this repository data, zipped)
* [stalker2-fullsize-map-64k-lossless.zip](https://drive.google.com/uc?export=download&id=1s2T6-wCxMsQOHGrcp3RfU7jR6LAiZGTh) (source data, 8 png chunks zipped in a single file)
* [Google Drive/Stalker 2 folder](https://drive.google.com/drive/folders/1Bpxfaakw_S6iOnrrx_C157DYMFRqRWzM) (my folder, you can download more stuff here, e.g. scripts and "extras")
* [Google Drive/Stalker2_Map folder](https://drive.google.com/drive/folders/1Ub0qDZ2P5nYlAcujbyqss3KkhSRfvfRi) (original data hosted by LongerWarrior, 8 chunks, about 5Gb total)
* [stalker2_map_joric.32768x32768.hq.jpg](https://drive.google.com/file/d/1zblPwn22soiv2_3HiCrLhwa6G04oTaBp) (a 32k image in high quality jpeg, 105 Mb, just in case)

The tileset was cut with [gentiles.py](https://github.com/joric/supraland/wiki/Scripts#gentilespy) from the 32k png image (the first 6 zoom levels) and then the last zoom level was cut separately from the 64k images using those scripts on the Google Drive. The JPEG compression was PIL default (75%).

More info on extracting the tileset is here: https://github.com/joric/maps/wiki/Stalker-2#tileset

## Extras

Added some extra layers (2024-12-20), you can also download them from [my Google Drive folder](https://drive.google.com/drive/folders/1Bpxfaakw_S6iOnrrx_C157DYMFRqRWzM) (extras.zip):

* extras/wb: `Stalker2/Content/_Stalker_2/maps/WorldMap/T_GLOBAL_MAP_BASE.uasset` (12951x12951 -> 16384x16384, jpg)
* extras/ld: `Stalker2/Content/_Stalker_2/maps/WorldMap/T_WorldMap_LDScheme.uasset` (4096x4096, png)
* extras/s1: https://www.nexusmods.com/stalker2heartofchornobyl/images/212 (8599x7452 -> 8192x8192, png)

With the added extras, the repository size is almost precisely 1GB allowed on GitHub Pages.

## Example

You can use this repository as a tileserver, minimal example:

```html
<!DOCTYPE html>
<html>
<head>
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"/>
<style>
html, body, #map {width:100%; height: 100%; margin: 0; padding: 0; }
</style>
<div id="map"></div>
<script>
window.onload = function() {
  const map = L.map('map', {
    crs: L.CRS.Simple,
    zoom: 0,
    center: [-256, 256],
    layers: [
      L.tileLayer('https://joric.github.io/stalker2_tileset/tiles/{z}/{x}/{y}.jpg', {
        tileSize: 512,
        maxZoom: 7,
        bounds: [[0,0],[-512,512]],
      })
    ],
  })
}
</script>
```

In-game markers use square CRS (about 812900 units wide). Drawing all markers would need an OpenGL layer (e.g. [Leaflet.PixiOverlay](https://github.com/manubb/Leaflet.PixiOverlay)) or [Leaflet.markercluster](https://github.com/Leaflet/Leaflet.markercluster). I use leaflet mostly for prototyping, then I convert to [Maptalks](https://github.com/maptalks).

* More about extracting markers from the game: https://github.com/joric/maps/wiki/Stalker-2#markers
* Example map (WIP): https://joric.github.io/stalker/

## Issues

There are random visible seams in the map, it's NOT from converting, it's in the game (1.0.3). Looking forward to update.

**Upd.** The seams are still there in 1.1.3 (e.g. Rostok factory):

![image](https://github.com/user-attachments/assets/77f53cc8-3882-4d80-8a90-d7a3d9afeea3)

## References

* https://www.reddit.com/r/stalker/comments/1hd6me2/stalker_2_map_in_full_64k_resolution/
* https://github.com/joric/maps/wiki/Fallout-London/
* https://joric.github.io/supraland/3d/
* https://github.com/joric/maps/wiki/Stalker-2/
