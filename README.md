# Gun prices: weekly lists

`listings.json` (used guns) and `listings-new.json` (new guns) hold guns that dealers had listed for sale when the lists were made: title, asking price and a link to each listing. New lists are made every Monday and read by the Gun prices Android app.

Prices are asking prices and can change. Each link goes to the dealer that has the gun.

`ammo.json`: ammo in stock at nine stores, with the median price per round recorded weekly for each caliber, both for range (FMJ) boxes and for all boxes, and the lowest price at each store. Monthly history from the [Ammo.com Ammo Price Index](https://ammo.com/ammo-prices) and the U.S. Bureau of Labor Statistics producer price index.

`sold.json`: used guns that stores have marked sold, at the last price they were listed for. These are last asking prices, not confirmed sale prices.

`news.json`: the week's five gun and ammo news stories, summed up in our own words, with links to the sources. Replaced every Monday.

`lists.json`: the date of each list, so the apps download only what is newer than theirs.

`updates.json`: the history of updates: what each app version added, changed or removed, and how many listings each Monday list added and removed.

`app/` holds the Gun prices apps for Android and Windows, and `pack.json`, the small signed updates that their Update button downloads.

`web/publish.py` holds the Gun prices web app for iPhone and iPad, and puts it on its own address when its owner runs it.
