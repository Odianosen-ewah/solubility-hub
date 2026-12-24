# Solubility Hub

A free solubility website with Hansen, Hildebrand and Raoult's law calculators, a 3D Hansen sphere, liquid-liquid miscibility checks, HSP estimation from structure and a summary of all three methods. Every page can be saved as a PDF.

Created by Odianosen I. Ewah.

## Put it online with GitHub Pages

1. Sign in at https://github.com (create a free account if you need one).
2. Click **New** (or the **+** menu, then **New repository**). Name it `solubility-hub`, choose **Public**, and click **Create repository**.
3. On the new repository page, click **uploading an existing file**.
4. Unzip the download. Open the `solubility-hub` folder and drag everything inside it (`index.html`, `README.md` and the whole `jsme` folder) into the upload box. Keep the `jsme` folder as a folder; the structure editor needs it.
5. Click **Commit changes**.
6. Go to **Settings**, then **Pages** in the left menu. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the branch **main** and the folder **/ (root)**, and click **Save**.
7. Wait one or two minutes, then refresh the Pages settings page. Your site address appears at the top, in the form `https://YOUR-USERNAME.github.io/solubility-hub/`.

To change the site later, upload a new `index.html` the same way; GitHub Pages updates within a few minutes.

## What it loads from the internet

- Plotly 2.35.2 (3D plot) from cdn.plot.ly
- html2canvas 1.4.1 and jsPDF 2.5.1 (PDF export) from cdnjs.cloudflare.com
- Google Fonts (Manrope, Source Sans 3)
- PubChem PUG REST, only when someone looks up a compound by name or formula

The JSME structure editor (BSD license) is included in the `jsme` folder. No accounts, keys or server are needed.
