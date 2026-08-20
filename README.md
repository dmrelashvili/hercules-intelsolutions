# Hercules website — GitHub Pages upload

This folder is a complete static website. No build step is required.

## Publish through GitHub's website

1. Sign in to GitHub as **dmrelashvili**.
2. Create a new repository named **hercules-intelsolutions** and choose **Public**.
3. Open the repository, select **Add file → Upload files**, and upload all five files from this folder—including the hidden file `.nojekyll`.
4. Commit the files to the `main` branch.
5. Open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch **main**, folder **/(root)**, then save.

The default address will be:

https://dmrelashvili.github.io/hercules-intelsolutions/

GitHub may take several minutes to publish it. The site contains public contact information and company-reported Hercules claims, so review it before making the repository public.

## Custom domain later

In **Settings → Pages**, enter a domain you own, such as `hercules.intelsolutions.com`. Your domain provider will then need a CNAME record pointing to `dmrelashvili.github.io`.
