Welcome to the wikipedia-viewer wiki!
# Cataloging the full range of Wikipedia API capabilities.

[text](url)

<!-- obsidian --><p>Almost everything on a Wikipedia article is reachable programmatically, for any article. All of these work for any title, and most are CORS-friendly (add <code>origin=*</code> on the Action API), so they run fine in a browser-only workflow.</p>
<p>Shorthand below: <strong>REST</strong> = <code>https://en.wikipedia.org/api/rest_v1</code> and <strong>API</strong> = <code>https://en.wikipedia.org/w/api.php</code>. Swap <code>Lady_of_the_Lake</code> for any title.</p>
<h2 data-heading="Images and media">Images and media</h2>

Goal | Call
-- | --
Lead image thumbnail and full-size original | REST/page/summary/Lady_of_the_Lake (thumbnail, originalimage)
Lead image at a size you choose | API?action=query&titles=Lady_of_the_Lake&prop=pageimages&pithumbsize=500&format=json&origin=*
Every image/video/audio file in the article | REST/page/media-list/Lady_of_the_Lake or API?action=query&titles=Lady_of_the_Lake&prop=images&imlimit=max
Any image resized, license and author info | API?action=query&titles=File:NAME.jpg&prop=imageinfo&iiprop=url\\|extmetadata&iiurlwidth=500
Direct link to any Commons file at a given width | https://commons.wikimedia.org/wiki/Special:FilePath/NAME.jpg?width=300 (docs)


<h2 data-heading="Combining calls">Combining calls</h2>
<p>The Action API lets you stack props in one request, which is useful for building a card for any article:</p>
<pre><code>https://en.wikipedia.org/w/api.php?action=query&#x26;titles=Lady_of_the_Lake|Excalibur&#x26;prop=extracts|pageimages|description|info&#x26;exintro=1&#x26;explaintext=1&#x26;exlimit=max&#x26;pithumbsize=300&#x26;inprop=url&#x26;redirects=1&#x26;format=json&#x26;origin=*
</code></pre>
<h2 data-heading="Gotchas">Gotchas</h2>
<ul>
<li>Add <code>redirects=1</code> on the Action API; the REST endpoints follow redirects automatically.</li>
<li>Disambiguation pages return a summary with <code>type: "disambiguation"</code> and usually no thumbnail.</li>
<li>Titles need URL-encoding (<code>encodeURIComponent</code>) and use underscores or spaces interchangeably.</li>
<li>Other languages and projects use the same endpoints on a different host (<code>fr.wikipedia.org</code>, <code>commons.wikimedia.org</code>, <code>en.wiktionary.org</code>).</li>
<li>Images and text carry their own licenses (mostly CC BY-SA); <code>extmetadata</code> gives you the attribution.</li>
</ul>
<p>Full references: <a href="https://en.wikipedia.org/api/rest_v1/" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://en.wikipedia.org/api/rest_v1/" data-tooltip-position="top">REST API</a> · <a href="https://www.mediawiki.org/wiki/API:Main_page" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://www.mediawiki.org/wiki/API:Main_page" data-tooltip-position="top">Action API</a> · <a href="https://www.mediawiki.org/wiki/API:REST_API" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://www.mediawiki.org/wiki/API:REST_API" data-tooltip-position="top">Core REST API</a></p>
<p>I can turn this into a single vanilla JS tool for your tools repo that takes any title and shows the thumbnail, summary, links, pageviews, and so on.</p>Almost everything on a Wikipedia article is reachable programmatically, for any article. All of these work for any title, and most are CORS-friendly (add `origin=*` on the Action API), so they run fine in a browser-only workflow.

Shorthand below: **REST** = `https://en.wikipedia.org/api/rest_v1` and **API** = `https://en.wikipedia.org/w/api.php`. Swap `Lady_of_the_Lake` for any title.

## Images and media

|Goal|Call|
|---|---|
|Lead image thumbnail and full-size original|`REST/page/summary/Lady_of_the_Lake` (`thumbnail`, `originalimage`)|
|Lead image at a size you choose|`API?action=query&titles=Lady_of_the_Lake&prop=pageimages&pithumbsize=500&format=json&origin=*`|
|Every image/video/audio file in the article|`REST/page/media-list/Lady_of_the_Lake` or `API?action=query&titles=Lady_of_the_Lake&prop=images&imlimit=max`|
|Any image resized, license and author info|`API?action=query&titles=File:NAME.jpg&prop=imageinfo&iiprop=url\|extmetadata&iiurlwidth=500`|
|Direct link to any Commons file at a given width|`https://commons.wikimedia.org/wiki/Special:FilePath/NAME.jpg?width=300` ([[docs](https://commons.wikimedia.org/wiki/Special:FilePath)](https://commons.wikimedia.org/wiki/Special:FilePath))|

## Text content

|Goal|Call|
|---|---|
|Short summary (plain text and HTML) plus description|`REST/page/summary/Lady_of_the_Lake`|
|Plain-text intro or full text|`API?action=query&titles=Lady_of_the_Lake&prop=extracts&exintro=1&explaintext=1` (drop `exintro` for the full text)|
|Full rendered HTML|`REST/page/html/Lady_of_the_Lake`|
|Mobile-optimized HTML|`REST/page/mobile-html/Lady_of_the_Lake`|
|Raw wikitext (including infobox source)|`https://en.wikipedia.org/w/index.php?title=Lady_of_the_Lake&action=raw`|
|Wikitext as JSON with metadata|`https://en.wikipedia.org/w/rest.php/v1/page/Lady_of_the_Lake`|
|Section list / table of contents|`API?action=parse&page=Lady_of_the_Lake&prop=sections&format=json&origin=*`|
|One section only|`API?action=parse&page=Lady_of_the_Lake&section=2&prop=text`|
|XML export|`https://en.wikipedia.org/wiki/Special:Export/Lady_of_the_Lake`|

## Links and structure

|Goal|Call|
|---|---|
|Outgoing wiki links|`API?action=query&titles=Lady_of_the_Lake&prop=links&pllimit=max`|
|Backlinks (what links _to_ the article)|`API?action=query&list=backlinks&bltitle=Lady_of_the_Lake&bllimit=max`|
|External links and references URLs|`API?action=query&titles=Lady_of_the_Lake&prop=extlinks&ellimit=max`|
|Categories|`API?action=query&titles=Lady_of_the_Lake&prop=categories&cllimit=max`|
|Templates used|`API?action=query&titles=Lady_of_the_Lake&prop=templates&tllimit=max`|
|Same article in other languages|`API?action=query&titles=Lady_of_the_Lake&prop=langlinks&lllimit=max`|
|Redirects pointing to it (aliases)|`API?action=query&titles=Lady_of_the_Lake&prop=redirects&rdlimit=max`|
|Similar articles|`API?action=query&list=search&srsearch=morelike:Lady_of_the_Lake`|

## Metadata and history

|Goal|Call|
|---|---|
|Page ID, length, last edited, protection, canonical URL|`API?action=query&titles=Lady_of_the_Lake&prop=info&inprop=url\|protection`|
|Revision history (who, when, edit summary)|`API?action=query&titles=Lady_of_the_Lake&prop=revisions&rvlimit=50&rvprop=timestamp\|user\|comment\|size` or `https://en.wikipedia.org/w/rest.php/v1/page/Lady_of_the_Lake/history`|
|Content of a specific old revision|`API?action=query&revids=123456&prop=revisions&rvprop=content&rvslots=main`|
|Contributors|`API?action=query&titles=Lady_of_the_Lake&prop=contributors`|
|Short description / Wikidata ID|`API?action=query&titles=Lady_of_the_Lake&prop=description\|pageprops&ppprop=wikibase_item`|
|Coordinates (places)|`API?action=query&titles=Eiffel_Tower&prop=coordinates`|

## Traffic and quality

|Goal|Call|
|---|---|
|Daily pageviews for any date range|`https://wikimedia.org/api/rest_v1/metrics/pageviews/per-article/en.wikipedia/all-access/user/Lady_of_the_Lake/daily/20260901/20261001` ([[docs](https://doc.wikimedia.org/generated-data-platform/aqs/analytics-api/)](https://doc.wikimedia.org/generated-data-platform/aqs/analytics-api/))|
|Recent pageviews (last ~60 days, quick)|`API?action=query&titles=Lady_of_the_Lake&prop=pageviews`|
|Predicted article quality class (stub, B, GA, etc.)|POST to the [[Lift Wing API](https://api.wikimedia.org/wiki/Lift_Wing_API)](https://api.wikimedia.org/wiki/Lift_Wing_API) `enwiki-articlequality` model|

## Structured data

The Wikidata ID from `pageprops` unlocks facts like birth dates, coordinates, and identifiers:

```
https://www.wikidata.org/wiki/Special:EntityData/Q12345.json
```

See [[Wikidata data access](https://www.wikidata.org/wiki/Wikidata:Data_access)](https://www.wikidata.org/wiki/Wikidata:Data_access).

## Discovery (not tied to one article)

|Goal|Call|
|---|---|
|Search with snippets|`API?action=query&list=search&srsearch=lake&srlimit=10`|
|Autocomplete / title suggestions|`API?action=opensearch&search=lady+of`|
|Random article (summary)|`REST/page/random/summary`|
|Articles near a lat/lon|`API?action=query&list=geosearch&gscoord=51.5\|-0.12&gsradius=10000`|
|All articles in a category|`API?action=query&list=categorymembers&cmtitle=Category:Arthurian_legend&cmlimit=max`|
|Today's featured article / most read / on this day|`REST/feed/featured/2026/10/06` and `REST/feed/onthisday/all/10/06`|

## Combining calls

The Action API lets you stack props in one request, which is useful for building a card for any article:

```
https://en.wikipedia.org/w/api.php?action=query&titles=Lady_of_the_Lake|Excalibur&prop=extracts|pageimages|description|info&exintro=1&explaintext=1&exlimit=max&pithumbsize=300&inprop=url&redirects=1&format=json&origin=*
```

## Gotchas

- Add `redirects=1` on the Action API; the REST endpoints follow redirects automatically.
- Disambiguation pages return a summary with `type: "disambiguation"` and usually no thumbnail.
- Titles need URL-encoding (`encodeURIComponent`) and use underscores or spaces interchangeably.
- Other languages and projects use the same endpoints on a different host (`fr.wikipedia.org`, `commons.wikimedia.org`, `en.wiktionary.org`).
- Images and text carry their own licenses (mostly CC BY-SA); `extmetadata` gives you the attribution.

Full references: [[REST API](https://en.wikipedia.org/api/rest_v1/)](https://en.wikipedia.org/api/rest_v1/) · [[Action API](https://www.mediawiki.org/wiki/API:Main_page)](https://www.mediawiki.org/wiki/API:Main_page) · [[Core REST API](https://www.mediawiki.org/wiki/API:REST_API)](https://www.mediawiki.org/wiki/API:REST_API)

I can turn this into a single vanilla JS tool for your tools repo that takes any title and shows the thumbnail, summary, links, pageviews, and so on.