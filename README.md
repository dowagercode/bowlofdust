# bowlofdust.com

The website for Bowl of Dust & Co. and Dandelion Lakewood, in a pixel-art style.
Plain HTML and CSS: no build step, nothing to install.

## Pages

| File | Address |
|---|---|
| index.html | / |
| events.html | /events |
| shows.html | /shows (every show since 2010, with PDF and CSV downloads in `files/`) |
| news.html | /news (one page per post in `news/`, cover art in `images/news/`) |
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

## Hosting on Cloudflare

The site runs as a Cloudflare Worker serving these files, connected to this repo.
`wrangler.jsonc` holds its settings, and `.assetsignore` keeps files like this README off the site.
Every push to `main` rebuilds it.

`_redirects` sends the old Bandzoogle addresses (/home, /press-kit-epk and the old /news/blog/... post links) to the new pages.

## Shows list

`shows.html`, `files/bowl-of-dust-shows.csv` and `files/bowl-of-dust-shows.pdf` were made from the
"Bowl of Dust performances" spreadsheet on Nov 27, 2026. Names of private hosts, a wedding couple and
a benefit were left off the public copies. To add a new show, add it to the spreadsheet and ask Claude
to rebuild them, or copy a line in `shows.html` by hand.

## Still to fill in

- [ ] `files/dandelion-lakewood-epk.pdf`: download the EPK PDF from the Bandzoogle press kit page
- [ ] Press photos in `images/` and a photo section on the press kit page
- [ ] Video titles on the videos page (they show as "Music video 1" and so on)
- [ ] Track players: swap the track list on the home page for Bandcamp embeds if you like
- [ ] Booking contact: the press kit page points to Instagram and Facebook for now
- [ ] Lyrics pages, if you want to keep them from Bandzoogle
