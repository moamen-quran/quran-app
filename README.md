# القرآن الكريم (Quran app backup)

Versioned backup of the static site. Each version is stored as base64 text parts in `backup/<version>/part.NN.txt`
(GitHub's web upload could not take a zip, so the zip is split into text).

Restore a version (for example v37):

    cat backup/v37/part.*.txt | base64 -d > moamen-quran-v37.zip
    sha256sum moamen-quran-v37.zip

Expected sha256 for v37: acdd38ee60fa098f5814e2c41edfb81b3b590b5e73b5950b23e1acf3d3287c8a

Unzip it and upload the folder to any static host. GitHub Pages deploys the version named in the file `DEPLOY`
through `.github/workflows/pages.yml`.

Content: Quran text from Tanzil (CC BY 3.0, https://tanzil.net/docs/text_license). Other sources and licences are listed on the app's credits page.
