# HumanWeb

A map of the web made by people, not scraped by a machine. It gathers fifteen hand-curated web directories and keeps each one in its own tab, so you always know which list a link came from.

The Curlie directory alone holds **2,619,031 links across 771,288 categories**. Across all fifteen sources the site indexes **2,660,351 links**. Every tab loads only its own files, and the whole thing runs as a static site with no server behind it.

Live at **https://zenithal-409.github.io/HumanWeb/**

## The sources

Curlie, FMHY, Awesome, Self-Hosted, Free for Dev, VLib, Public APIs, Dev Books, Build Your Own X, Privacy Tools, Useful Sites, OpenWebSearch, Common Crawl, List of Web and Awesome Website Tools.

## What you can do

- Browse Curlie's category tree; each category loads only when you open it.
- Deep-link to any Curlie category and share the address.
- Search and filter each of the other sources from its own tab.
- Move between sources without mixing their lists.

The entire Adult tree and any category whose path contains "anime" are left out across every source.

## Running it yourself

The large data files are not stored in the usual source tree; the site expects them under the data folder. With the data in place:

```bash
npm install
npm run dev
```

Run `npm run build` to produce the static site.
