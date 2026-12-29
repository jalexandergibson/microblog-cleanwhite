# CleanWhite for Micro.blog

A ready-to-install Micro.blog theme inspired by `zhaohuabing/hugo-theme-cleanwhite`, structured as a Micro.blog theme plug-in and updated for **Hugo 0.158** (the current Micro.blog default).

## Included Features
- `plugin.json` with UI settings for header background image, slogan, sidebar bio, avatar URL, sidebar toggle, and conversation replies.
- `config.json` and `theme.toml` so Micro.blog treats this as a full theme plug-in.
- Full support for **titleless micro-posts** and titled long-form articles.
- Micro.blog **IndieWeb endpoints** (Webmention, Micropub, Microsub, IndieAuth, RSS, JSON Feed, Podcast feed).
- Microformats2 markup (`h-feed`, `h-entry`, `e-content`, `p-name`, `dt-published`, `u-url`).
- Dedicated `list.archivehtml.html` and `list.photoshtml.html` templates.
- Zero-dependency CSS (`static/css/cleanwhite.css`) that avoids SCSS/Hugo Pipes compatibility issues.
- Uses `.Site.Params.author` instead of deprecated `.Site.Author` for Hugo 0.158 compatibility.

## How to Install on Micro.blog
1. Unzip `microblog-cleanwhite.zip`.
2. Push the contents to a public **GitHub repository** (e.g. `https://github.com/<your-username>/microblog-cleanwhite`).
3. In Micro.blog, open **Design → Edit Custom Themes → New Theme**.
4. Give it a name (e.g., `CleanWhite`) and paste your GitHub repository URL into the **Clone URL** field.
5. Return to **Design**, select **CleanWhite** from the **Theme** dropdown, and click **Update Blog Settings**.
6. Configure optional settings (header image URL, slogan, bio, etc.) via **Plug-ins → CleanWhite → Settings**.
