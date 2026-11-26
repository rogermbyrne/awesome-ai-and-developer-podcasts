# Contributing

Thanks for helping keep this list accurate. Pull requests that add, fix or remove a podcast are welcome.

## What gets listed

We list a podcast when these are all true:

- Its main listeners are developers, or people who build software and AI products, such as security teams, data teams and engineering managers.
- It published an episode in the last 90 days, and its RSS feed, Apple Podcasts page or Spotify page shows the date.
- It has a working site or show page where someone can listen.
- It is an audio or video podcast. Newsletters, blogs, YouTube channels without a podcast feed and social accounts are out of scope.
- It is about software, AI, security, data, cloud or the business of building them. General business and news shows are out of scope unless a large part of each episode is about technology.

We remove a podcast when it has not published an episode for 90 days, when its site stops working, or when it moves away from developer and AI topics.

## Where to add it

The [README](README.md) is an index of topics. Each topic has a page under [lists/](lists/), and [lists/podcasts-with-audience-figures.md](lists/podcasts-with-audience-figures.md) collects shows that state a public audience figure.

Add the podcast to the right topic page, and to the audience-figures page if it states a public figure. Sort each table A to Z by name. Do not sort by audience size.

## Entry format

Use one table row:

```
| [Name](https://example.com/) | Who listens to it and what it covers, in one plain sentence. | [14k average listens per month](https://example.com/sponsor/) | Weekly | [Site](https://example.com/) |
```

- Description: one sentence on the listeners and the topics. Skip words like "best", "top", "leading" or "must-listen".
- Public audience figure: the number the show states in public, written the way the show writes it, with the period or scope (for example per month, per episode, a network total or an all-time total) and a link to the source. If the show states more than one figure, list each with its scope. If there is no public figure, write Not stated. Do not estimate a number, and do not sort by these figures.
- Frequency: how often it publishes, for example Weekly, Weekdays or Every two weeks. Work it out from the episodes in the feed over the last 90 days, not from the show's own blurb or what it used to do. Keep frequency words out of the description.
- Link: the show's own site or show page. Use its Apple Podcasts page only when the site has expired, and say so in notes. Maintainers link shows BuySellAds sells to their BuySellAds Discover page with `?utm_source=github&utm_medium=referral&utm_campaign=awesome-podcasts`; contributors do not need to add that. Add a sponsor info link only when it is a page where the show itself offers advertising or sponsorship, such as a sponsor page or media kit.

## Update the data file

Add the same podcast to [data/podcasts.csv](data/podcasts.csv) with these columns:

| Column | What to put in it |
| --- | --- |
| name | Podcast name |
| category | Topic name from the README |
| url | Show site or show page |
| discover_url | Leave empty (maintainers fill this in) |
| sponsor_page | Sponsor or advertising page, if public |
| cadence | Same as the Frequency cell |
| audience_public | The show's own figure, if public, written the way the show writes it |
| audience_metric | What the figure counts, for example "downloads per month" or "downloads per episode" |
| audience_source | URL where that figure appears, or "BuySellAds Discover profile (read YYYY-MM-DD)" when the figure comes from a Discover page |
| audience_figure | The same figure as a plain number when it is a single monthly count (for example 25000), or leave empty |
| source_url | The URL of the page that states the figure (for Discover-sourced rows, the Discover page) |
| other_figures | Further public figures (per episode, all-time, network total or similar), with the scope and where you found them |
| last_episode_date | Date of the most recent episode you found, as YYYY-MM-DD |
| last_episode_source | The RSS feed URL, or the Apple Podcasts or Spotify page, where you found that date |
| feed_url | The RSS feed URL |
| apple_url | The Apple Podcasts page |
| sells_via_bsa | Leave empty (maintainers fill this in) |
| notes | Anything a reviewer should know |

## Changing or removing an entry

If you host or produce a podcast on this list and something is wrong, open a pull request or an issue with the correct details and a link that shows them.

## About the maintainers

BuySellAds maintains this list and sells sponsorships in some of the podcasts on it. Those with a BuySellAds Discover page link to it; every other podcast links to its own site (or to its Apple Podcasts page where its site has expired, noted in the CSV), and the CSV marks which is which. Podcasts do not need to work with BuySellAds to get on the list, and the order is A to Z, never paid.
