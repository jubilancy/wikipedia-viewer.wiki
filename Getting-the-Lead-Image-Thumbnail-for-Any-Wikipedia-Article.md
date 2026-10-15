Yes, for any Wikipedia article, there are a few ways to get its lead image thumbnail.

**1. REST summary API (easiest, one call)**

```
https://en.wikipedia.org/api/rest_v1/page/summary/Lady_of_the_Lake
```

The JSON response includes `thumbnail.source` (a ready-made thumb URL, ~320px wide) and `originalimage.source` (full size). Swap `Lady_of_the_Lake` for any article title (underscores for spaces).

**2. MediaWiki Action API (lets you pick the size)**

```
https://en.wikipedia.org/w/api.php?action=query&titles=Lady_of_the_Lake&prop=pageimages&pithumbsize=250&format=json&origin=*
```

`pithumbsize` sets the width in pixels, and `origin=*` makes it work from browser JavaScript (CORS). It's also batchable: join multiple titles with `|`.

**3. Resize an existing thumb URL**

The URL you pasted follows a pattern: `.../thumb/e/e2/FILE.jpg/250px-FILE.jpg`. You can change `250px` to another width (e.g. `500px`) and it generates that size on demand. Note that Wikimedia only serves certain standard widths reliably to avoid abuse (e.g. 120, 250, 330, 500, 960), and the `?utm_*` params at the end are optional and can be dropped.

**Browser JS example**

```js
async function wikiThumb(title) {
  const r = await fetch(
    `https://en.wikipedia.org/api/rest_v1/page/summary/${encodeURIComponent(title)}`
  );
  const d = await r.json();
  return d.thumbnail?.source ?? null; // null if the article has no lead image
}

wikiThumb("Lady_of_the_Lake").then(console.log);
```

**Caveats**
- Articles without a lead image return no `thumbnail` field, so handle that case.
- Wikimedia asks for a descriptive `User-Agent` on heavy automated use (browsers send one automatically, so casual client-side use is fine).
- For other language editions, change the subdomain (`fr.wikipedia.org`, etc.).

Docs: [[Wikipedia REST API](https://en.wikipedia.org/api/rest_v1/)](https://en.wikipedia.org/api/rest_v1/) · [[MediaWiki PageImages API](https://www.mediawiki.org/wiki/Extension:PageImages)](https://www.mediawiki.org/wiki/Extension:PageImages)

If you'd like, I can write this up as a small vanilla JS tool for your tools repo (type a title, get the thumbnail).