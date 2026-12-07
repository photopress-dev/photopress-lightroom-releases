# Changelog

Each version's notes are also on its [release](https://github.com/photopress-dev/photopress-lightroom-releases/releases).

## 1.0.2

- License checks keep working as Polar updates its API. If a version ever can't check its license, it keeps publishing for 30 days and says which version to update to.

## 1.0.1

- Links from the plugin to photopress.io and to checkout say which plugin and version they came from, and which link was clicked. They carry nothing about you.

## 1.0.0

The first release.

- Publish from **File › Export**, or as a Lightroom **Publish Service** that updates edited photos with one click.
- Photos already on the site are **replaced in place**, matched by file name, including names WordPress changed on upload and names with accents in either Unicode form. **Duplicate existing images** uploads them as new copies instead.
- **Add images to a page's gallery**, with an optional gallery anchor for pages with several galleries, and **Remove existing images from the gallery** to replace a gallery's images with the published set.
- **Attach new images to a page**, chosen from the site's recent posts and pages.
- Publishing is refused, before anything is uploaded, if a photo is larger than the site's size limit.
- Several websites, set up in **File › Plug-in Manager › PhotoPress**. **Test Connection** checks the site, the login, PhotoPress, the account's permissions, and the WordPress features publishing needs.
- A 14-day trial, then a license key, activated in **File › Plug-in Manager › PhotoPress** on up to two computers.
- The plugin says when a newer version is available, with a link to download it, and when a major version will stop getting updates. It checks at most once a day, after publishing, and sends nothing about you.
- New export settings start as JPEG, quality 85, 2560 px on the long edge, with location metadata removed.
