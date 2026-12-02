# Gene Sorter

Gene Sorter is a single-page, browser-only data-prep tool for bioinformatics. It reads bulk Ensembl FASTA files (cDNA or CDS, `.fa` or `.fa.gz`) for one or more species, pulls out only the genes you list, and gives you a zip with one combined FASTA file per gene plus a `report.txt`. Everything runs locally in your browser: your files are never uploaded anywhere, and large `.gz` files are streamed line by line so the page stays responsive.

## How to use

1. Open the page and drop in your FASTA files (or press **Choose files**). Give each file a species label, such as `dog` or `human`. It is pre-filled from the file name.
2. Type your gene symbols (commas, spaces or new lines), for example `MAOA, DRD4, COMT`. Choose **longest transcript only** (default), **first transcript only** or **all transcripts**.
3. Press **Sort genes**, check the green ticks and red crosses, then press **Download zip**.

No data handy? Press **Try an example** to load a tiny built-in demo.

Notes:
- Symbols are matched exactly (case-insensitive) against `gene_symbol:` in the header, or `gene_name:` if that is missing. `IGF1` will not match `IGF1R`.
- Output records are named `>species`, or `>species_transcriptID` when "all transcripts" is chosen. Sequences are wrapped at 60 characters.
- Two files given the same species label are merged under that label.

## Publish with GitHub Pages

1. Create a new GitHub repository and upload `index.html` and `README.md` to the root.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and the `/ (root)` folder, then **Save**.
4. After a minute or two your app is live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

The only external resource is JSZip 3.10.1, loaded from cdnjs. Use a recent Chrome, Edge, Firefox or Safari (the app needs `DecompressionStream`).
