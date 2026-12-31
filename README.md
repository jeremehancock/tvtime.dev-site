# tvtime.dev-site

The home page of [tvtime.dev](https://tvtime.dev): a single place for my media projects,
[Marquee](https://getmarquee.now), [Glimpse](https://getglimpse.now), [Cinemetric](https://cinemetric.dev),
[Episodarr](https://episodarr.tvtime.dev), [CLIX](https://clix.tvtime.dev) and
[Ludanta](https://github.com/jeremehancock/Ludanta). It looks like a TV channel guide, with each project as a channel.

Plain HTML and JavaScript with no build step.

- `index.html`: the page (the TV, the static between channels, the guide, and the remote keypad on phones).
- `data/data.json`: the projects. To add one, add an entry with its `channel` number, `name`, `tagline`,
  `description`, `category`, `tags`, `logo`, `url` and `github`. Leave out `url`
  if the project has no website, and its GitHub page is used instead. The guide is sorted by channel number.
- `images/projects/`: each project's logo.

To try it locally, run `php -S localhost:8000` (or any static web server) in this folder and open
http://localhost:8000. Opening `index.html` straight from disk won't work, because the page has to fetch
`data/data.json`.

## How it gets onto tvtime.dev

tvtime.dev is built from a separate repository that also serves a few other things on the same domain. When it
builds, it downloads this repository's `main` branch and puts these files in place. **After pushing a change here,
redeploy tvtime.dev in Coolify** for it to go live.

## License

[MIT](LICENSE)

## AI Disclosure

This project was created with the help of AI.
