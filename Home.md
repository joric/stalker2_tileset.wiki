Welcome to the stalker2_tileset wiki!

* Live demo: https://joric.github.io/stalker2_tileset/

I hosted the tileset on GitHub to have an access from other project and support the community.
It's just a little bit under 1GB allowed on GitHub Pages. I cannot use LFS storage because serving LFS files is not supported by GitHub Pages.

Please DO NOT download the files directly from the repository, it's slow. You can use it as tileserver or download below. 

### Download

You can download the entire tileset here (Google Drive, medium quality 512 px JPG tiles, full map is 65536x65536):

* [stalker2_tileset.64k.jpg.512px.zip](https://drive.google.com/file/d/1Wh10QwyhzCdtOpP8Fjx8ZMPoXVHeqerW) (822M)

You can look for high quality lossless source on [S.T.A.L.K.E.R. 2 Moding Community Discord](https://discord.gg/WNrwkbkqZv). LongerWarrior managed to export full resolution (64k x 64k) map in 8 horizontal chunks. The bitmaps for each region for high/low/medium mips are in one of the paks, dont recall whih, it is a SRLE asset. Search for SRLE in FModel, ask for help. You can't extract it normally, it is not an asset FModel can process, you need to extract raw bitmap data and convert it to typical container/format.

* [LongerWarrior's Google Drive folder, chunks 1-8](https://drive.google.com/drive/folders/1Ub0qDZ2P5nYlAcujbyqss3KkhSRfvfRi) (about 5Gb total)

Processing a 64k image is kind of hard so I combined those chunks into a single 32k 100 Mb jpeg (png would be 1.8 Gb).

* [stalker2_map_joric.32768x32768.hq.jpg](https://drive.google.com/file/d/1zblPwn22soiv2_3HiCrLhwa6G04oTaBp) (105 Mb)
* [My Google Drive/Stalker 2 folder](https://drive.google.com/drive/folders/1Bpxfaakw_S6iOnrrx_C157DYMFRqRWzM) (You can download more stuff here, see scripts directory for example)

There's a seam in the middle of the map, it's not bad converting, it's in the game (1.0.3). Looking forward to a fix.

![vHP6v3w](https://github.com/user-attachments/assets/ad19a5e2-2ee1-4946-a67c-f2fccf3650fa)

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

