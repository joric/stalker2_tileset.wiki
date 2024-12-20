Welcome to the stalker2_tileset wiki!

This repository hosts stalker 2 PDA tileset in the original 65536 x 65536 resolution (4 gigapixels) in 512 x 512 px jpeg tiles.

* Minimal example: https://joric.github.io/stalker2_tileset (just the tiles)
* Larger example: https://joric.github.io/stalker (with search, vector overlays and 60k markers) ([Source](https://github.com/joric/stalker))

Current game version is 1.0.3.

I hosted the tileset on GitHub to have an access from other project and support the community.
It's just a little bit under 1GB allowed on GitHub Pages. I cannot use LFS storage because serving LFS files is not supported by GitHub Pages.
Usage:

```js
L.tileLayer('https://joric.github.io/stalker2_tileset/tiles/{z}/{x}/{y}.jpg', {tileSize: 512, maxNativeZoom: 7});
```

Please do not download the images directly from GitHub. You can use it as tileserver or use the links below. 

2024-12-20: Added some extra layers, you also can download them from my Google Drive folder below.

* extras/wb: "World Base" from `Stalker2/Content/_Stalker_2/maps/WorldMap/T_GLOBAL_MAP_BASE.uasset`
* extras/ld: "LD Scheme" from `Stalker2/Content/_Stalker_2/maps/WorldMap/T_WorldMap_LDScheme.uasset`
* extras/s1: "Stalker 1" from https://www.nexusmods.com/stalker2heartofchornobyl/images/212

## Download

You can download the entire tileset here (Google Drive, medium quality 512 px JPG tiles, full map is 65536x65536):

* [stalker2_tileset.64k.jpg.512px.zip](https://drive.google.com/uc?export=download&id=1Wh10QwyhzCdtOpP8Fjx8ZMPoXVHeqerW) (822M)

You can look for high quality lossless source on [S.T.A.L.K.E.R. 2 Moding Community Discord](https://discord.gg/WNrwkbkqZv). LongerWarrior managed to export full resolution (64k x 64k) map in 8 horizontal chunks. It is in T_WorldMap_UDIM.uasset. It's virtual texture and all mips data are in ubulk. You can't extract it normally, it is not an asset FModel can process, it needs patching for large data. More info here https://github.com/joric/maps/wiki/Stalker-2#tileset

* [Google Drive/Stalker2_Map folder](https://drive.google.com/drive/folders/1Ub0qDZ2P5nYlAcujbyqss3KkhSRfvfRi) (hosted by LongerWarrior, chunks 1-8 of 8, about 5Gb total)
* [stalker2-fullsize-map-64k-lossless.zip](https://drive.google.com/uc?export=download&id=1s2T6-wCxMsQOHGrcp3RfU7jR6LAiZGTh) (mirror, just in case, same 8 chunks but zipped in a single file)

Processing a 64k image is kind of hard so I combined those chunks into a single 32k 100 Mb jpeg (png would be 1.8 Gb).

* [stalker2_map_joric.32768x32768.hq.jpg](https://drive.google.com/file/d/1zblPwn22soiv2_3HiCrLhwa6G04oTaBp) (105 Mb)
* [Google Drive/Stalker 2 folder](https://drive.google.com/drive/folders/1Bpxfaakw_S6iOnrrx_C157DYMFRqRWzM) (You can download more stuff here, e.g. scripts and "extras")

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

Markers use square CRS (about 812900 units wide). Drawing 100k+ markers would need an OpenGL layer (e.g. [Leaflet.PixiOverlay](https://github.com/manubb/Leaflet.PixiOverlay)) or [Leaflet.markercluster](https://github.com/Leaflet/Leaflet.markercluster). I use leaflet mostly for prototyping, then I convert to [Maptalks](https://github.com/maptalks).

Example map (WIP): https://joric.github.io/stalker/

## References

* https://www.reddit.com/r/stalker/comments/1hd6me2/stalker_2_map_in_full_64k_resolution/
* https://github.com/joric/maps/wiki/Fallout-London/
* https://github.com/joric/maps/wiki/Stalker-2/
* https://joric.github.io/supraland/3d/
