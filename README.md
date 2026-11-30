# Applied Geography Commission website

Website of the Applied Geography Commission (C24.03) of the International Geographical Union.

The site is one static page (`index.html`) with no build step, so GitHub Pages serves it as it is.

## Deploying to GitHub Pages

1. Create a new public repository on GitHub, for example `agc-igu`. Creating it under a GitHub organisation (for example `appliedgeography`) rather than a personal account makes it easier to hand over when the steering committee changes.
2. Upload `index.html`, `README.md` and `.nojekyll` to the root of the repository (Add file > Upload files, then commit).
3. Go to Settings > Pages. Under "Build and deployment", choose "Deploy from a branch", select `main` and `/ (root)`, and save.
4. After a minute or two the site appears at `https://<account>.github.io/<repository>/`.

### Custom domain (optional)

To use a domain such as `appliedgeography.org`, add it under Settings > Pages > Custom domain, then create the DNS records GitHub lists there with your domain registrar. Tick "Enforce HTTPS" once the certificate has been issued.

## Updating the site

All content is in `index.html`. On GitHub, open the file, click the pencil icon, edit, and commit. The live site updates within a minute or two.

- **New meeting:** copy one `<li>` block in the `meetings` list, paste it at the top, and change the year, title, place and dates. Add the city to the `route` list in the hero too.
- **Upcoming events:** replace the text in the `upcoming` box.
- **Steering committee:** edit the `people` list.
- **Publications:** copy a block in the `publications` section.

## Handover

When the chair or steering committee changes, add the incoming chair as a collaborator (or organisation owner) and tell the IGU Secretary-General the site's address.

## Old site

Earlier posts and programmes are still on https://agcigu.wordpress.com/. Some links on that site (old registration pages, the 2015 and 2016 programmes) point to files hosted only there, so keep the WordPress site, or set it to redirect here, rather than deleting it.
