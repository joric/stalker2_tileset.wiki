Welcome to the stalker2_tileset wiki!

This repository hosts stalker 2 PDA tileset in the original 65536 x 65536 resolution (4 gigapixels) in 512 x 512 px jpeg tiles.

* Live demo: https://joric.github.io/stalker2_tileset

I hosted the tileset on GitHub to have an access from other project and support the community.
It's just a little bit under 1GB allowed on GitHub Pages. I cannot use LFS storage because serving LFS files is not supported by GitHub Pages.

Use it as so:

```js
L.tileLayer('https://joric.github.io/stalker2_tileset/tiles/{z}/{x}/{y}.jpg', {tileSize: 512, maxZoom: 7});
```

The map example is minimal, may be much better with canvas rendering and edge buffer. Here's a larger example:

* Live demo: https://joric.github.io/stalker It's pretty heavy, 60000+ markers. Still no container and trigger references.

Please do not download the files directly from GitHub. You can use it as tileserver or use the links below. 

## Download

You can download the entire tileset here (Google Drive, medium quality 512 px JPG tiles, full map is 65536x65536):

* [stalker2_tileset.64k.jpg.512px.zip](https://drive.google.com/file/d/1Wh10QwyhzCdtOpP8Fjx8ZMPoXVHeqerW) (822M)

You can look for high quality lossless source on [S.T.A.L.K.E.R. 2 Moding Community Discord](https://discord.gg/WNrwkbkqZv). LongerWarrior managed to export full resolution (64k x 64k) map in 8 horizontal chunks. The bitmaps for each region for high/low/medium mips are in one of the paks, dont recall whih, it is a SRLE asset. Search for SRLE in FModel, ask for help. You can't extract it normally, it is not an asset FModel can process, you need to extract raw bitmap data and convert it to typical container/format.

* [Google Drive/Stalker2_Map folder](https://drive.google.com/drive/folders/1Ub0qDZ2P5nYlAcujbyqss3KkhSRfvfRi) (hosted by LongerWarrior, chunks 1-8 of 8, about 5Gb total)
* [stalker2-fullsize-map-64k-lossless.zip](https://drive.google.com/file/d/1s2T6-wCxMsQOHGrcp3RfU7jR6LAiZGTh) (mirror, just in case, same 8 chunks but zipped in a single file)

Processing a 64k image is kind of hard so I combined those chunks into a single 32k 100 Mb jpeg (png would be 1.8 Gb).

* [stalker2_map_joric.32768x32768.hq.jpg](https://drive.google.com/file/d/1zblPwn22soiv2_3HiCrLhwa6G04oTaBp) (105 Mb)
* [Google Drive/Stalker 2 folder](https://drive.google.com/drive/folders/1Bpxfaakw_S6iOnrrx_C157DYMFRqRWzM) (You can download more stuff here, see scripts directory for example)

The tileset was cut with [gentiles.py](https://github.com/joric/supraland/wiki/Scripts#gentilespy) from the 32k image (the first 6 zoom levels) and then the last zoom level was cut separately from the 64k images using those scripts on the Google Drive. The JPEG compression was PIL default (75%).

There's a seam in the middle of the map, it's not bad converting, it's in the game (1.0.3). Looking forward to the next update.

![vHP6v3w](https://github.com/user-attachments/assets/ad19a5e2-2ee1-4946-a67c-f2fccf3650fa)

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

Stalker 2 uses a proprietary plugin that stores all the metainfo in .cfg files. You don't have to read .umap, most of the data is in the .cfg files that are in the "Stalker2/Content/GameLite/GameData/SpawnActorPrototypes" folder.

For the markers you'd have to scan all .cfg files in GameData and extract spawn coordinates and other properties. I personally just use FModel to export all .cfg files as raw data, then read them from the disk.

See https://github.com/joric/maps/wiki/Stalker-2/ for details.

The region information is in Stalker2/Content/LevelBitmaps/T_Regions_Map.uasset it is a 2048x2048 greyscale texture that marks regions. Each region has its own color. It's not very web friendly because it needs pixel manipulation. The file is just 20 kb though:

![T_Regions_Map](https://github.com/user-attachments/assets/47a5a923-7230-495a-b201-f7cc13242b4a)

To identify the markers, draw them all in the square CRS (about 812800 units wide) and compare them to the existing maps.
Drawing 100k+ markers would need an OpenGL layer (e.g. [Leaflet.PixiOverlay](https://github.com/manubb/Leaflet.PixiOverlay)) or [Leaflet.markercluster](https://github.com/Leaflet/Leaflet.markercluster).

![Untitled](https://github.com/user-attachments/assets/d1db638f-ffd7-4a10-a328-39774f7ab720)

Though using Leaflet is not the best choice, probably, because 3D elevation really helps, I used maptalks for 3D.

## References

* https://www.reddit.com/r/stalker/comments/1hd6me2/stalker_2_map_in_full_64k_resolution/
* https://github.com/joric/maps/wiki/Fallout-London/
* https://github.com/joric/maps/wiki/Stalker-2/
* https://joric.github.io/supraland/3d/
