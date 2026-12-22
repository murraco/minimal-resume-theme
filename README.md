# Minimal Resume Theme

Minimal one-page resume theme for Jekyll, with an animated particle background and all content in YAML

[![Netlify Status](https://api.netlify.com/api/v1/badges/24d80ae8-c3d9-4645-a6d8-9e97fc8dec3c/deploy-status)](https://app.netlify.com/sites/jekyll-theme-minimal-resume/deploys)

A single-page resume with an animated particle hero, contact icons and an expertise section driven by a YAML file, so the content needs no HTML editing. See it in the [live demo](https://jekyll-theme-minimal-resume.netlify.app). Based on the [Particle](https://github.com/nrandecker/particle) theme by [Nathan Randecker](https://github.com/nrandecker).

[![Resume hero with the name, title and contact icons over an animated particle background](screenshot.png)](https://jekyll-theme-minimal-resume.netlify.app)

## Features

- Single page with a hero, a bio, an expertise grid and a footer, with smooth anchor scrolling.
- Animated particle background. Particles and smooth scrolling turn off for visitors who prefer reduced motion.
- Expertise panels, headings and Devicon icons come from `_data/expertise.yml`.
- Contact icons for email, LinkedIn, GitHub, Twitter, Instagram, Facebook and Medium; a key left unset hides its icon.
- Optional "Open to work" badge.
- Canonical, Open Graph and Twitter card tags, plus JSON-LD `Person` data.
- Responsive layout. Deploys to GitHub Pages, Netlify or any static host.

## Stack

Jekyll 3.10 through the `github-pages` gem, Gulp 5 with Dart Sass, particles.js and sweet-scroll, Font Awesome and Devicon icon fonts (self-hosted) and Docker Compose for previews. Montserrat and Antic Slab load from Google Fonts, so the page requests `fonts.googleapis.com` and `fonts.gstatic.com`. Exact versions are in `Gemfile.lock` and `package-lock.json`.

## Architecture

Gulp compiles Sass, JavaScript and fonts from `src/` into `assets/`. Only `main.css`, `main.js` and the fonts there are generated; `particles.min.js` and `sweet-scroll.min.js` are vendored. `assets/` is committed, so GitHub Pages or any static host can build with Jekyll alone. Jekyll renders `index.html` through the `default` layout, whose includes read `_config.yml` and `_data/expertise.yml`.

```mermaid
flowchart LR
  src["src/<br>Sass and JS"] -->|"npm run build:assets"| assets["assets/<br>CSS and JS"]
  assets --> jekyll["jekyll<br>build"]
  layouts["_layouts/<br>_includes/"] --> jekyll
  data["_config.yml<br>_data/"] --> jekyll
  jekyll --> site["_site/<br>the built site"]
```

## File structure

```text
minimal-resume-theme/
├── .gitattributes           # marks src/styles/lib as vendored for GitHub's language bar
├── .github/
│   └── dependabot.yml       # monthly dependency updates
├── .ruby-version            # pinned Ruby
├── _config.yml              # site and profile settings
├── _data/
│   └── expertise.yml        # "What I Do" panels: titles, copy, Devicon classes
├── _includes/
│   ├── head.html            # meta tags, Open Graph, JSON-LD
│   ├── header.html          # hero: name, title, contact icons
│   ├── about.html           # bio and expertise panels
│   └── footer.html          # footer and script tags
├── _layouts/
│   └── default.html         # assembles the includes
├── src/                     # sources of the generated assets: edit these
│   ├── styles/              # Sass partials and main.scss
│   ├── js/app.js            # particles.js and sweet-scroll setup
│   └── fonts/               # Font Awesome and Devicon webfonts
├── assets/                  # Gulp output plus vendored particles.js and sweet-scroll, committed
├── docker/
│   └── entrypoint-dev.sh    # entrypoint of the development container
├── Dockerfile               # preview image
├── docker-compose.yml       # preview stack
├── docker-compose.dev.yml   # development stack with the repo bind-mounted
├── Gemfile                  # Jekyll through the github-pages gem
├── Gemfile.lock             # locked gem versions
├── gulpfile.js              # sass, js, fonts and jekyll tasks
├── index.html               # entry page, sets the layout
├── LICENSE                  # MIT
├── package.json             # npm scripts and Gulp dependencies
├── package-lock.json        # locked npm versions
└── screenshot.png           # image shown in this README
```

## Quick start

Requirements: Ruby 3.3.14 (pinned in `.ruby-version`), [Bundler](https://bundler.io/) and Node.js 24 or newer.

[Fork the repository](https://github.com/murraco/minimal-resume-theme/fork) first so the site is yours, then clone your fork:

```bash
git clone https://github.com/<your-username>/minimal-resume-theme.git
cd minimal-resume-theme
bundle install
npm ci
npm run serve
```

Open `http://localhost:4000`, then put your details in `_config.yml` and `_data/expertise.yml` (see [Configuration](#configuration)). `npm run serve` compiles `src/` into `assets/`, starts `jekyll serve --livereload` and recompiles when `src/` changes. Jekyll reloads `_data/` on save but reads `_config.yml` only at start, so restart the command after editing it. If Bundler cannot find the version the lockfile was built with, run `gem install bundler:2.5.22`.

| Command | What it does |
|---|---|
| `npm run build` | Compiles `src/` into `assets/`, then builds the site into `_site/` |
| `npm run build:assets` | Compiles `src/` into `assets/` only |

Without Ruby or Node installed, preview with Docker Compose. The site is baked into the image, so rebuild to see changes:

```bash
docker compose up --build
```

Then open `http://localhost:4000`.

To work on the site in a container with the repo bind-mounted (same address), use the development stack:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build
```

It compiles `src/` and reads `_config.yml` only at start, so restart it after changing either.

To serve on another port, set `JEKYLL_PORT` under `environment` for the `site` service in `docker-compose.dev.yml` (Compose does not pass your shell's variable on) and map the same port under `ports` in `docker-compose.yml`.

## Configuration

Everything is set in `_config.yml` and `_data/expertise.yml`. The theme needs no API keys or `.env` files. Set `url` and `baseurl` before you deploy: without `url`, the canonical, `og:url` and `og:image` tags come out as relative paths.

| Key | Default | Purpose |
|---|---|---|
| `title` | none | `<title>` and Open Graph title |
| `description` | none | Meta description, cut at 160 characters |
| `url` | none | Site address with protocol, for example `"https://your-domain.example"`; canonical, `og:url` and `og:image` are built from it |
| `baseurl` | none | Subpath of the site, for example `/resume` |
| `lang` | `en` | Value of `<html lang>` |
| `social_image` | `/assets/favicon.png` | Open Graph and Twitter image, as a path from the site root |
| `og_locale` | `en_US` | Value of `og:locale` |
| `theme_color` | none | Mobile browser chrome color, for example `"#1a222c"` |
| `username` | none | Name in the hero and in the JSON-LD data |
| `user_title` | none | Line under the name |
| `user_titles` | none | List of titles; the first one replaces `user_title` |
| `user_description` | none | Short bio shown below the hero |
| `open_to_work` | none | `true` shows an "Open to work" badge |
| `email` | none | Email icon, as a `mailto:` link |
| `linkedin_username` | none | LinkedIn icon |
| `github_username` | none | GitHub icon |
| `twitter_username` | none | Twitter icon; also sets the `twitter:creator` tag |
| `instagram_username` | none | Instagram icon |
| `facebook_username` | none | Facebook icon |
| `medium_username` | none | Medium icon; takes precedence over `medium_url` |
| `medium_url` | none | Medium icon, as a host without protocol, for example `yourprofile.medium.com` |

A contact key left unset hides its icon. `user_titles` shows only its first entry, with a blinking cursor, and exposes the whole list as `window.__RESUME_TITLES__` for your own script; nothing in the theme rotates it. For a network that is not listed, add a link to `_includes/header.html` following the existing ones. The footer credit is plain HTML in `_includes/footer.html`.

`_data/expertise.yml` has an `intro_title` and a list of `sections`, each with a `title`, a `body`, an optional `highlight` caption and an optional list of `icons` (class names from [Devicon](https://devicon.dev/)). The grid has three columns from 768 px up, so three panels read best.

The hero background, the footer colors and the 768 px breakpoint are Sass variables in `src/styles/_vars.scss`; the other colors are set in the partials next to it. The particles are configured in `src/js/app.js` (see [particles.js](https://github.com/VincentGarreau/particles.js/) for the options). Run `npm run build` or `npm run serve` afterwards so `assets/` is regenerated.

## Testing

There are no automated tests. Verify a change with `npm run build`, then serve `_site/` over HTTP and open `http://localhost:4000`:

```bash
bundle exec ruby -run -e httpd _site -p 4000
```

Opening `_site/index.html` from the disk does not work, because the page loads its CSS and scripts from root-relative paths such as `/assets/css/main.css`.

## Contribution

- Report issues
- Open a pull request with improvements
- Spread the word

## License

Released under the [MIT License](LICENSE).

## Support

Questions or problems? [Open an issue](https://github.com/murraco/minimal-resume-theme/issues).
