Welcome to the stalker2_tileset wiki!

The tileset was updated to 1.5 (2025-06-25).

* Live demo: https://joric.github.io/stalker2_tileset/

There is also an interactive map based on these tilesets:

* Live demo: https://joric.github.io/stalker/
* Wiki: https://github.com/joric/maps/wiki/Stalker-2

## Tiles

This is Stalker 2 PDA map in the original 65536 x 65536 resolution (4 gigapixels) in 512 x 512 px jpeg tiles.

Uploaded to GitHub to have an access from other projects and support the community.
It's just a little bit under 1GB allowed on GitHub Pages. I cannot use LFS storage because serving LFS files is not supported.
Usage:

```js
L.tileLayer('https://joric.github.io/stalker2_tileset/tiles/{z}/{x}/{y}.jpg', {tileSize: 512, maxNativeZoom: 7});
```

## Download

The PDA map is in `T_WorldMap_UDIM.uasset`, it's a 64k virtual texture that FModel can't process (see the scripts section below).

* [Google Drive/Stalker2_Map folder](https://drive.google.com/drive/folders/1Ub0qDZ2P5nYlAcujbyqss3KkhSRfvfRi) old version (1.0.2, Dec 1 2024), hosted by LongerWarrior, 8 chunks, about 5Gb total. Current update have less fog of war (starting from the 1.3), use scripts to extract the newer images from the game.

Don't scrape GitHub Pages to get tiles. Either checkout the [repository](https://github.com/joric/stalker2_tileset.git), or (better) just use this project as a tileserver.

## Scripts

You can use scripts from the scripts directory to extract and re-generate the tileset from the game. The last zoom level is generated separately from the chunks because PIL cannot handle 64k images. Use `extract.cmd` to get the `.ubulk`, then `vt_simple.py` to export chunks, then `chunks_to_32k.py` to get a 32k image, then `make_tiles.cmd` to make first zoom levels, then `chunks_to_last_level.py` to generate tiles for the last zoom level.

* Scripts directory: https://github.com/joric/stalker2_tileset/tree/main/scripts
* More info: https://github.com/joric/maps/wiki/Stalker-2#tileset

## Extras

Added some extra layers from 1.0.2 (2024-12-20):

* extras/wb: `Stalker2/Content/_Stalker_2/maps/WorldMap/T_GLOBAL_MAP_BASE.uasset` (12951x12951 -> 16384x16384, jpg)
* extras/ld: `Stalker2/Content/_Stalker_2/maps/WorldMap/T_WorldMap_LDScheme.uasset` (4096x4096, png)
* extras/s1: https://www.nexusmods.com/stalker2heartofchornobyl/images/212 (8599x7452 -> 8192x8192, png)

"LD" in T_WorldMap_LDScheme.uasset possibly means "Low Detail". Or "Longer Days". Or "Last Day". Not sure.

Added new layer from 1.5.2 (2025-07-27):

* extras/wl: `Stalker2/Content/_Stalker_2/maps/WorldMap/T_GLOBAL_MAP_LEGEND.uasset` (8192x8192, jpg, see [Reddit](https://www.reddit.com/r/stalker/comments/1jzrjwf/stalker_2_we_need_cut_locations_to_be_brought_back/n5eb801/)) 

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

There are random visible seams in the map, it's NOT from converting, it's in the game since 1.0. See the Rostok factory.

* 2025-03-18: 1.3 - did not remove the seams but partially removed fog of war (generators, etc.) 
* 2025-06-25: 1.5 - the last checked update, same map as 1.3, the seams are still there.

![image](https://github.com/user-attachments/assets/77f53cc8-3882-4d80-8a90-d7a3d9afeea3)

## References

* https://www.reddit.com/r/stalker/comments/1hd6me2/stalker_2_map_in_full_64k_resolution/
* https://www.reddit.com/r/stalker/comments/1jzrjwf/stalker_2_we_need_cut_locations_to_be_brought_back/
* https://github.com/joric/maps/wiki/Fallout-London/
* https://joric.github.io/supraland/3d/
* https://github.com/joric/maps/wiki/Stalker-2/
