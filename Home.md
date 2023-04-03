# steam-market-fetcher
A Node.js wrapper for the Steam Community Market API.

## Documentation
When you `require()` the module, the [`SteamMarketFetcher`](https://github.com/SnaBe/node-steam-market-fetcher/blob/master/index.js#L10) class is returned. This page lists all methods (properties are private) available from that class.

However, you must first instantiate a new module instance and supply it with your preferred dev options.

Below is a `CommonJS` example:
```js
// Require the module 
const SteamMarketFetcher = require('steam-market-fetcher');
// and supplying your options
const Fetcher = new SteamMarketFetcher({ 
    currency: 'EUR',
    format: 'json'
});
```

A list of constructor options is available [here](https://github.com/SnaBe/node-steam-market-fetcher/wiki/Constructor-options).

## Methods
All methods support both `callbacks` and `async`/`await`.

Also, **please note**: Function parameters are all supplied in a single object. If one or more are omitted, the function resorts to its default values.

### constructor (options)
* `options` - All options are optional and are not required for creating new steam-market-fetcher instances. 
  * `currency` - Any valid currency used by the Steam Community Market (Defaults to USD).
  * `format` - Any valid data format accepted by the Steam Community API (Defaults to JSON).
  * `CDN` - Your Steam account's own CDN data for CS:GO items and their image URLs.

Constructs a new `steam-market-fetcher` instance.

### getItemPrice ({ market_hash_name, appid, callback })
* `market_hash_name` - The item's universal market name.
* `appid` - The app that owns the item.
* `callback` - Optional, called when a response is available. If omitted the function returns a promise.
  * `error` - An `Error` object on failure, or `null` on success.
  * `response` - The response object.

Gets the Steam Community Market price from the listing matching the `market_hash_name` and `appid`. 

### getItemImage ({ market_hash_name, appid, size, callback })
* `market_hash_name` - The item's universal market name.
* `appid` - The app that owns the item.
* `size` - Optional parameter for a desired image size (Defaults to 360x360 pixels).
* `callback` - Optional, called when a response is available. If omitted the function returns a promise.
  * `error` - An `Error` object on failure, or `null` on success.
  * `image` - The URL to the image.

Retrieves a Steam CDN Image URL from the first market listing matching the `market_hash_name` and `appid`.

### getItemPriceHistory({ market_hash_name, appid, cookie, callback })
* `market_hash_name` - The item's universal market name.
* `appid` - The app that owns the item.
* `cookie` - A `steamLoginSecure` cookie obtained from Steamcommunity.com. This parameter is required as you must be logged into Steam to perform the request. 
* `callback` - Optional, called when a response is available. If omitted the function returns a promise.
  * `error` - An `Error` object on failure, or `null` on success.
  * `response` - The response object.


Gets the Steam Community Market price from the listing matching the `market_hash_name` and `appid`. 

[Guide - Obtaining your steamLoginSecure cookie from the Chrome browser.](https://github.com/SnaBe/node-steam-market-fetcher/wiki/Obtaining-your-steamLoginSecure-cookie-from-the-Chrome-browser.)

### getMarketListings ({ query, descriptions, appid, start, callback })
* `query` - The query value narrows down the search, an optional parameter that defaults to an empty state.
* `descriptions` - If set, includes the `query` value in the item's description properties when searching for matches. 
* `appid` - The app that owns the items.
* `start` - The market listing from which to start the request, an optional parameter that defaults to 0 (The first item listed on the market for that app).
* `callback` - Optional, called when a response is available. If omitted the function returns a promise.
  * `error` - An `Error` object on failure, or `null` on success.
  * `response` - The response object.

Gets the current Steam Community Market listings for the app matching `appid` and `query`.

## Examples
For now, there are some examples available in the [test](https://github.com/SnaBe/node-steam-market-fetcher/blob/master/test/test.js) directory. 

## Support 
Feel free to create an issue if you need to report any bugs or have a suggestion for a new feature.