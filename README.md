# Airway Planimetry

[Open the live application](https://dimasbayu-f.github.io/airway-planimetry/)

A browser-local research prototype for comparing area stenosis in two bronchoscopic still frames. Open **index.html** in a current browser, or serve this folder with GitHub Pages. No installation, image uploads to a server, or account required.

Use **Try a sample** to open a published bronchoscopic photograph. In follow-up mode the sample pair shows the same case before dilation and 50 days later. Load your own baseline and follow-up PNG, JPEG or WebP. Adjust the cyan reference and amber residual contours using the handles or keyboard-accessible fine controls. The comparison shows follow-up minus baseline in percentage points and relative to baseline. The latter is undefined when baseline is zero.

Stenosis is 100 × (1 − residual lumen area / reference ellipse area). The ±10% centering check uses the image center on each axis. The 10 mm working distance is operator-confirmed. Reference and residual areas must be anatomically appropriate and comparable in scale. The outer reference is an ellipse. For an irregular opening choose **Editable curve** and drag, add or remove points. The curve passes through its control points. Use **Zoom to lumen** and choose **Fine**, **Local** or **Broad** to adjust the extent of each drag. Its sampled outline’s shoelace area and area centroid drive the measurement and centering check. Record the airway site and respiratory phase for paired frames. The displayed degree adapts [Freitag et al., Table 2](https://doi.org/10.1183/09031936.00132804) with inclusive upper bounds of 0, 25, 50, 75, 90 and 100 percent. This research prototype estimates projected area and has not been validated for clinical use.

The three sample photographs are cropped from panels A–C of Figure 2 in [Fang, You, Sha & Xiao (2016)](https://doi.org/10.1186/s13019-016-0417-z), under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). No third-party scripts, analytics, or remote image processing.
