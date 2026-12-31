# Label Check ingredient data

`ingredients.json` is the ingredient list the Label Check app reads. This repo is public and holds only ingredient data. Never add keys, app code, photos, or anything about a person.

**Not a guarantee anything is 100% safe. Not medical advice.** Every entry says "needs_review" until someone has read its sources.

## Publish a new version

1. In the app, open Settings > Developer tools > Ingredient list, make changes, and export.
2. Replace `ingredients.json` here with the exported file. Keep the name the same.

The `version` number must go up each time, or the app ignores the file. The app also keeps its current copy if the new file is broken. GitHub can take about five minutes to serve a new copy.
