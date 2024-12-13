Welcome to the stalker2_tileset wiki!

* Live demo: https://joric.github.io/stalker2_tileset/

I hosted the tileset on GitHub to have an access from other project and support the community.

It's just a little bit under 1GB allowed on GitHub Pages.

Please DO NOT download tiles directly from the repository, you can use it as tileserver or download below.

### Download

You can download the entire tileset here (Google Drive, 841 Mb):

* https://drive.google.com/file/d/1Wh10QwyhzCdtOpP8Fjx8ZMPoXVHeqerW

It's in medium quality JPG 512x512 px tiles, 7 zoom levels, full map is 64k (65536x65536).

You can also download the lossless source here (Google Drive, 8 65536x8192 strips, about 5 GB):

* https://drive.google.com/drive/folders/1Ub0qDZ2P5nYlAcujbyqss3KkhSRfvfRi

### Details

The map can be extracted from resources, it is a SRLE asset (search for SRLE).

You can download high quality source directly from here:

65536x65536 image in 8 horizontal chunks by LongerWarrior from [stalker modding community discord](https://discord.gg/WNrwkbkqZv)

* https://discord.com/channels/1296237928552599652/1296241532789067797/1314964686269317120
* https://drive.google.com/drive/folders/1Ub0qDZ2P5nYlAcujbyqss3KkhSRfvfRi

Managed to combine them into a single 32768x32768 hq 100 Mb jpeg (png would be 1.8 Gb).

* https://drive.google.com/drive/folders/1Bpxfaakw_S6iOnrrx_C157DYMFRqRWzM

There's a seam in the middle of the map, it's not bad converting, it's in a game (chunk_5).

Also see this Reddit post: https://www.reddit.com/r/stalker/comments/1h96mur/the_oko_detector_is_also_in_the_game_files/m1ngft0/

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
      L.tileLayer('https://joric.github.io/stalker2_tileset/{z}/{x}/{y}.jpg', {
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
