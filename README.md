# Nameless

Martin André's blog at <https://blog.mandre.org/>. Hugo builds the site using
local templates and the original Lanyon CSS. No Ruby or Node.js is required.

## Write and preview

Install Hugo (CI uses `0.173.2`), then run:

```sh
hugo server
```

Open <http://localhost:1313/>. Add posts to `content/posts/` with a `title`,
`date`, and optional `tags` in their front matter. Set `draft: true` to keep a
post out of production, and use `hugo server -D` to preview drafts. To build
without serving, run `hugo build`; the output goes to `_site/`.

Existing posts have explicit `url` and `params.atomID` values. Keep these
unchanged when editing a post so that old links and feed subscriptions keep
working. Static assets live in `static/public/` and are served at `/public/`.

## Publish

GitHub Actions builds pull requests and deploys only from `main`. For the
one-time migration, select **GitHub Actions** under **Settings → Pages → Source**
when ready to merge. Keep `blog.mandre.org` as the Pages custom domain and
leave DNS unchanged. If the push to `main` has already happened, run **Build
and deploy Hugo** manually from the **Actions** tab using `main`.

Lanyon was created by [Mark Otto](https://github.com/mdo) and is distributed
under the [MIT license](LICENSE.md).
