[![Version](https://img.shields.io/jetbrains/plugin/v/net.aivory.helper.kirby)](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.kirby) [![Downloads](https://img.shields.io/jetbrains/plugin/d/net.aivory.helper.kirby)](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.kirby) [![Rating](https://img.shields.io/jetbrains/plugin/r/stars/net.aivory.helper.kirby)](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.kirby)

# Helper for Kirby

Pay once, no subscription: image tools, plugin install, and blueprint field forms for your Kirby site. Also a media gallery, a PHP server preview, and one-click plugin install.

![Helper for Kirby](docs/images/01-overview.png)

Helper for Kirby has no subscription. It works offline. The addon list falls back to a built-in list, and addon install needs Composer.

This repository takes issues only. It holds no source code. The plugin is a paid plugin from [AIVory](https://aivory.net).

## Install

1. Open **Settings > Plugins > Marketplace** in your IDE.
2. Search for **Helper for Kirby**.
3. Click **Install**, then restart the IDE.

You can also install it from the [Marketplace page](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.kirby).

Open a project that has a Kirby site, then open the tool windows **Kirby Navigator** (left), **Kirby Workspace** (bottom), and **Kirby Content** (right). A welcome balloon shows at the first start. Reopen it from **Help > Helper for Kirby: Welcome**. The tour is in **Help > Helper for Kirby: Tour**. Kirby is a PHP CMS, so PhpStorm is a natural IDE.

## What it does

The Helper adds three tool windows and two editor tabs. Kirby has no front matter, so the Kirby Fields editor tab replaces the Front Matter tab.

| Window | Tab | What you do there |
|---|---|---|
| Kirby Navigator (left) | Content tree | Browse the page folders of `content/`, with drafts marked |
| Kirby Workspace (bottom) | Media | Search the media files, copy a path, delete files |
| Kirby Workspace (bottom) | Addons | Search, one-click install, and uninstall packages with Composer |
| Kirby Workspace (bottom) | Quality | Run a quality audit with scores for SEO, accessibility, and performance |
| Kirby Workspace (bottom) | Deploy | Add a deploy target and write its config file |
| Kirby Workspace (bottom) | Images | Set resize, quality, WebP, and responsive sizes. Open the image editor from Media (crop, rotate, flip, resize) |
| Kirby Content (right) | Content | Create new content |
| Kirby Content (right) | Page Layout | Build a page layout |
| Editor | Kirby Fields | Edit the fields of a content `.txt` file in a form, with the fields of its blueprint |
| Editor | Preview | Open a content file in the Preview tab of the editor, with the PHP built-in server started for you |

The plugin also adds a Kirby Server run configuration (`php -S localhost:8000 kirby/router.php`), and these entries in the Tools menu: Refresh Content, Start Dev Server, Stop Dev Server, and Addon Manager.

## Screenshots

**Edit fields in Kirby Fields**

![Edit fields in Kirby Fields](docs/images/02-front-matter.png)

**Optimize, generate sizes, convert to WebP**

![Optimize, generate sizes, convert to WebP](docs/images/06-images.png)

**Audit speed, SEO and accessibility**

![Audit speed, SEO and accessibility](docs/images/07-quality.png)

**Sketch a page, copy the ASCII wireframe**

![Sketch a page, copy the ASCII wireframe](docs/images/03-page-layout.png)

**Install and remove Kirby plugins**

![Install and remove Kirby plugins](docs/images/04-addons.png)

**Deploy to Netlify, Vercel or GitHub Actions**

![Deploy to Netlify, Vercel or GitHub Actions](docs/images/05-deploy.png)

## Price

- \$14.90 for an individual license, \$19.90 for an organization license
- One-time purchase, no subscription
- 50% off for universities and educational organizations, startups, and non-profits
- 40% off for former student license holders

## Feedback

We are a young plugin. Bug reports and ideas are welcome.

- Open an [issue](https://github.com/aivorynet/helper-for-kirby-jetbrains/issues) in this repository.
- Leave a [review](https://plugins.jetbrains.com/plugin/https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.kirby) on the Marketplace.
- Write to support@aivory.net.

## Documentation

- [Tutorials](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.kirby): open the Tutorials tab on the Marketplace page

## Videos

Videos are not published yet.

## Kronk CMS Manager

Need every static site generator and AI features? See [Kronk CMS Manager](https://plugins.jetbrains.com/plugin/29886-kronk-cms-manager).

## License

The plugin is proprietary. The license terms are shown at purchase on the JetBrains Marketplace.

Helper for Kirby is an independent plugin and is not affiliated with Content Folder GmbH & Co. KG or JetBrains.
