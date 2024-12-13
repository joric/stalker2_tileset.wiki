Welcome to the stalker2_tileset wiki!

* Live demo: https://joric.github.io/stalker2_tileset/

I hosted the tileset on GitHub to have an access from other project and support the community.
It's just a little bit under 1GB allowed on GitHub Pages. I cannot use LFS storage because serving LFS files is not supported by GitHub Pages.

Please DO NOT download the files directly from the repository, you can use it as tileserver or download below.

This is taken from game version 1.0.3.

### Download

You can download the entire tileset here (Google Drive, 841 Mb):

* https://drive.google.com/file/d/1Wh10QwyhzCdtOpP8Fjx8ZMPoXVHeqerW

It's in medium quality JPG 512x512 px tiles, 7 zoom levels, full map is 64k (65536x65536).

You can also download high quality lossless source from here, it's a full resolution(64k x 64k) map in 8 horizontal chunks:

* https://drive.google.com/drive/folders/1Ub0qDZ2P5nYlAcujbyqss3KkhSRfvfRi

Extracted by [LongerWarrior](https://discord.com/channels/1296237928552599652/1296241532789067797/1314964686269317120) from the [Stalker Modding Community Discord](https://discord.gg/WNrwkbkqZv).

The bitmaps for each region for high/low/medium mips are in one of the paks, dont recall whih, it is a SRLE asset. Search for SRLE in FModel, ask @LongerWarrior for help. You can't extract it normally, it is not an asset FModel can process, you need to extract raw bitmap data and convert it to typical container/format. 

I've managed to combine them into a single 32768x32768 hq 100 Mb jpeg (png would be 1.8 Gb).

* https://drive.google.com/drive/folders/1Bpxfaakw_S6iOnrrx_C157DYMFRqRWzM

There's a seam in the middle of the map, it's not bad converting, it's in a game (chunk_5).

### Example

You can use this repository as a tileserver, minimal example:

```html
<!DOCTYPE html>
<html lang="en">
<head>
<base target="_top">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="shortcut icon" type="image/x-icon" href="data:," />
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
        maxNativeZoom: 7,
        maxZoom: 7,
        bounds: [[0, 0],[-512,512]],
      })
    ],
  })
}
</script>
```

## References

* https://github.com/joric/maps/wiki/Fallout-London
* https://www.reddit.com/r/stalker/comments/1hd6me2/stalker_2_map_in_full_64k_resolution/

