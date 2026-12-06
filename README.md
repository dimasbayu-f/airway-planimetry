# Airway Planimetry

[Open the live application](https://dimasbayu-f.github.io/airway-planimetry/)

A browser-local research prototype for comparing area stenosis in two bronchoscopic still frames. Open **index.html** in a current browser, or serve this folder with GitHub Pages. No installation, image uploads to a server, or account required.

Use **Try a sample pair** for a synthetic example. Load your own baseline and follow-up PNG, JPEG or WebP. Adjust the cyan reference and amber residual contours using the handles or keyboard-accessible fine controls. The comparison shows follow-up minus baseline in percentage points and relative to baseline. The latter is undefined when baseline is zero.

Stenosis is 100 × (1 − inner ellipse area / outer ellipse area). The ±10% centering check uses the image center on each axis. The 10 mm working distance is operator-confirmed. Reference and residual areas must be anatomically appropriate and comparable in scale. This tool measures ellipse geometry and has not been validated for clinical use.

The public examples are synthetic. No third-party scripts, analytics, or remote image processing.
