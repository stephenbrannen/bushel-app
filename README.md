# bushelapp.org

The website for Bushel, a Mac menu bar app that shows token usage and plan limits for AI coding agents. It is plain HTML and CSS, served by GitHub Pages at <https://bushelapp.org>.

## Change the site

1. Branch from `main` and edit the pages, `style.css` or the images.
2. Run the checks:

   ```sh
   npm ci
   npm run build   # copies the published files into _site/
   npm run lint    # HTML and CSS linters, then scripts/check-site.mjs on _site/
   ```

3. Open a pull request. The `Lint and check` job must pass before it can merge.
4. Merging to `main` deploys the site. The deploy job then checks that the live site serves the new files.

Only committed web files are published: pages, CSS, images, MP4 and WebM video, XML, text and `CNAME`. To use a new kind of file, add its extension in `scripts/build-site.mjs`. The check fails if a page links to a file that isn't published.

`style.css` starts with the stylesheet shared by bushelapp.org, corralapp.org and swathapp.org, including the colour palette. Keep that part identical across the three sites.

`CNAME` holds the domain. `npm run check` fails if it changes.

## How deploys work

`.github/workflows/site.yml` builds `_site/`, checks it, and deploys that same folder. This needs Pages to deploy from GitHub Actions: in Settings › Pages, set Source to "GitHub Actions".

To redeploy without a change, run the Site workflow by hand on `main`.

## Roll back

* **A bad change:** revert its commit on `main`. The revert deploys like any other change.
* **The deploy workflow itself is broken:** switch Pages back to deploying from the branch, then start a build:

  ```sh
  gh api -X PUT repos/stephenbrannen/bushel-app/pages -f build_type=legacy -f 'source[branch]=main' -f 'source[path]=/'
  gh api -X POST repos/stephenbrannen/bushel-app/pages/builds
  ```
