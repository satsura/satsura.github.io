# Personal App Websites

**Static GitHub Pages websites and support information for personal apps.**

This repository hosts public project information, product pages and support resources. Application source code is maintained separately; these are web-facing static assets.

[Live site](https://satsura.github.io/)

## Featured apps

- [Ovela](https://satsura.github.io/ovela/): bedside clock, alarms and sleep sounds for iPhone.
- [TapPaw](https://satsura.github.io/tappaw/): walk diary for you and your dog.

## Stack

HTML, CSS and static web assets, served via GitHub Pages.

## Repository structure

- `index.html`: entry point linking featured apps.
- `ovela/`: public Ovela pages.
- `tappaw/`: public TapPaw pages.
- Additional folders contain independent static pages and prototypes.

## Local preview

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://localhost:8000/` to review the pages. No build step is required for the static entry point.

## Maintenance

Use the individual project folders for product-specific changes. Check existing links and deployed pages before publishing; keep application source code and private configuration out of this repository.
