# Magdeburg car parks and events

A one-page website about how events change car park occupancy in Magdeburg.

- `site/index.html` is the whole website. Open it in a browser to view it locally.
- `render.yaml` tells Render to host the `site` folder as a static site. There is no build step.

## Host it on Render

1. Push `render.yaml` and the `site` folder to the root of a GitHub repository.
2. In the Render dashboard, choose **New > Static Site** and connect the repository.
3. Enter `echo "No build needed"` as the build command and `site` as the publish directory, then deploy.

Render updates the website after each push to the branch you chose. You can also choose **New > Blueprint**, which reads the settings from `render.yaml`.

## Change a presenter's name

Edit the line that starts with `const WHO=` in `site/index.html`.
