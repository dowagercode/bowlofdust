# bowlofdust.com

The website for Bowl of Dust & Co. and Dandelion Lakewood, in a pixel-art style.
Plain HTML and CSS: no build step, nothing to install.

## Pages

| File | Address |
|---|---|
| index.html | / |
| events.html | /events |
| news.html | /news |
| videos.html | /videos |
| press-kit.html | /press-kit |
| work-samples.html | /work-samples |
| 404.html | shown for any missing page |

All the colours and fonts live in `css/style.css`. Change a colour once at the top
(the `--pink`, `--teal`, `--sun` lines) and every page follows.

## Editing

Each page has a note at the top of its main section saying how to add a show,
a news post or a video: copy one block, change the words, save, push.
Every push to the `main` branch goes live on its own after a minute or so.

## Hosting on Cloudflare Pages

1. In Cloudflare: Workers & Pages > Create application > Pages > Connect to Git.
2. Pick this repository.
3. Framework preset: None. Build command: leave blank. Build output directory: `/`
4. Save and Deploy. The site appears at `<project-name>.pages.dev`.

`_redirects` sends the old Bandzoogle addresses (/home, /press-kit-epk) to the new pages.

## Still to fill in

- [ ] `files/dandelion-lakewood-epk.pdf`: download the EPK PDF from the Bandzoogle press kit page
- [ ] Press photos in `images/` and a photo section on the press kit page
- [ ] Video titles on the videos page (they show as "Music video 1" and so on)
- [ ] Track players: swap the track list on the home page for Bandcamp embeds if you like
- [ ] Booking contact: the press kit page points to Instagram and Facebook for now
- [ ] Lyrics pages, if you want to keep them from Bandzoogle
