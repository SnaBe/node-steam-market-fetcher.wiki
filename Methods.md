### constructor (options)
* options - All options are optional and are not required for creating new steam-market-fetcher instances. 
  * currency - Any valid currency used by the Steam Community Market (Defaults to USD).
  * format - Any valid data format accepted by the Steam Community API (Defaults to JSON).

Constructs a new `steam-market-fetcher` instance.

### getItemPrice (market_hash_name, appid)
* market_hash_name - The item's universal market name.
* appid - The ID of the app which owns the item.

Gets the Steam Community Market price from the listing matching the `market_hash_name` and `appid`. 

### getItemImage (market_hash_name, appid, px)
* market_hash_name - The item's universal market name.
* appid - The ID of the app which owns the item.
* px - Optional parameter for a desired image size (Defaults to 360x360 pixels).

Retrieves a Steam CDN Image URL from the first market listing matching the `market_hash_name` and `appid`.

### getItemPriceHistory(market_hash_name, appid, cookie)
* market_hash_name - The item's universal market name.
* appid - The ID of the app which owns the item.
* A `steamLoginSecure` cookie obtained from Steamcommunity.com. This parameter is required as you must be logged into Steam to perform the request. 

Gets the Steam Community Market price from the listing matching the `market_hash_name` and `appid`. 

[Obtaining your steamLoginSecure cookie from the Chrome browser.](https://github.com/SnaBe/node-steam-market-fetcher/wiki/Obtaining-your-steamLoginSecure-cookie-from-the-Chrome-browser.)

### getMarketListings (appid, start)
* appid - The ID of the app which owns the items.
* start - The market listing from which to start the request, an optional parameter that defaults to 0 (The first item listed on the market for that app).
* query - The query value narrows down the search, an optional parameter that defaults to an empty state.
* descriptions - If set, includes the `query` value in the item's description properties when searching for matches. 

Gets the current Steam Community Market listings for the game matching `appid` and `query`.

