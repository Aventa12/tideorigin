# TideOrigin

A responsive static site for **tideorigin.com**, hosted on GitHub Pages with serverless **Time notes** publishing via the GitHub Contents API.

## Publish

In repository Settings → Pages, choose **Deploy from a branch**, branch **main**, folder **/ (root)**. No dependencies or build step are needed.

The main views are `?page=home`, `?page=about`, `?page=notes` (**Time notes**), and `?page=contact`.

## Time notes (Serverless Notes & Photos)

- Click the **`+`** icon in the top-right corner of any page to post a new Time note (text + up to 4 optional photos).
- On first use in a browser, enter a GitHub Fine-grained Personal Access Token scoped to `Aventa12/tideorigin` with **Repository permissions → Contents: Read and write**.
- The token is stored only in your local browser (`localStorage` / `sessionStorage`) and is never committed to the repository.
- Published notes are stored in `notes.json`, and attached photos are compressed client-side and saved under `uploads/`.
