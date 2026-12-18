# Upgrade ShipLabel to MultiObjectLabel with multi-class YOLO annotation

Draw horizontal bounding boxes around ships in SAR imagery and export single-class YOLO detection labels. ShipLabel runs locally in a desktop browser. It has no build step, external scripts, or upload service.

## Start labeling

1. Download [ShipLabel.html](ShipLabel.html) using GitHub’s **Download raw file** button. Open the saved file in Chrome or Edge.
2. Choose **Open JPG** and select a JPG, PNG, or WebP image. For a large SAR scene, use a display image with the same pixel dimensions as the image you plan to train on.
3. Zoom in and drag a box around each ship. Keep wakes outside the box. Review ambiguous returns before including a scene in training.
4. Choose **Save YOLO TXT**. Check your Downloads folder and keep the latest label file paired with its image. Browsers may append a number to repeat downloads.
5. To resume, open the original image, then choose **Load TXT**. Files must contain class 0 horizontal boxes.

| Action | Mouse or keyboard |
| --- | --- |
| Zoom | Wheel, + or − |
| Pan | Right drag |
| Draw | Left drag |
| Delete | Right click inside a box |
| Undo | Ctrl+Z |
| Save | Ctrl+S |

## Label format

Each line contains `0 x_center y_center width height`. Coordinates are normalized to the original image width and height. Class 0 means ship. For example, a centered 20 × 10 pixel box on a 100 × 100 image gives

```text
0 0.500000000 0.500000000 0.200000000 0.100000000
```

Export an empty file only after checking that the entire scene contains no ships.

## Scope

Labels are manual. Zoom does not recover missing detail. There is no automatic saving, TIFF decoding, georeferencing, rotated-box support, or patch generation. Save before switching scenes. Images and annotations stay in the browser until you download your labels. No dataset is included.
