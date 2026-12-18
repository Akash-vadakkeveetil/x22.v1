# Technical Blog Writing Desk

This is a separate authoring project for the polished technical blog. It is not linked from the public portfolio navigation.

## Run it

Open PowerShell in the website repository folder and run:

```powershell
python -m http.server 4173
```

Then open `http://localhost:4173/blog-editor/` in a recent Chrome or Edge browser. The editor uses the browser's folder picker, so it must run on `localhost` rather than be opened as a `file://` page.

## Write and publish

1. Choose **Connect blog folder** and select the website repository's `content/blog` folder.
2. Write in Markdown; the right pane shows the rendered article preview.
3. **Save draft** stores a private working draft in this browser only.
4. **Publish to website** writes the article Markdown source as a JSON data file and updates `content/blog/posts.json` in the connected website folder.
5. Review the changes, then commit and push them to publish the article with the website.

The published site reads `posts.json` and each article's JSON data file from `content/blog`. Keep drafts out of that folder until they're ready to publish.
