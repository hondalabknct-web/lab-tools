# Microscope Image Crop & Scale Bar

A tool for preparing microscope photos taken with a smartphone for use in lab reports.
It is a single HTML file: just open it in a browser. No installation is required, it works offline, and your images are never sent anywhere.

## When to use it

- Photos taken by holding a smartphone up to the eyepiece include the round field-of-view frame
- You want to crop the centre of every photo to the same size
- You want to add a scale bar to your photos

## How to use

1. Open the HTML file in a browser.
2. Load a calibration image of a stage micrometer and specify a known distance (e.g. 100 µm) to calibrate.
3. Load a microscope photo of your specimen. The bright field circle is detected automatically and the centre is cropped. You can also adjust the detected position manually.
4. Check the scale bar length and save the image.

Take the calibration image and specimen photos at the same magnification and under the same conditions.
You need to recalibrate for each magnification.

## Notes

- If automatic detection fails on a photo, adjust the centre position manually.
- Saving is by long-press only (there is no share button).
- Automatic processing is a guide only. Please make the final check yourself.

## Development

The base of this tool was created with Muse, and its operation was verified by Claude and the developer.
However, no guarantee is made. Please use it at your own responsibility.

## License

You are free to use and modify this tool. We would be glad if you use it in classes or research.
No permission is needed to distribute modified versions.
