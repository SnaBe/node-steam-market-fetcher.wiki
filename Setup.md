# Pre-setup
Before continuing, you should have [installed and imported the module](https://github.com/SnaBe/node-steam-market-fetcher/wiki/Installing-&-importing-the-module) to your project folder/file. 

You should also decide on the currency in which you wish Steam to return the price data. Along with that, you also have the option to choose in what data format the price data should be returned. If you are unsure about what currencies or data format is available,  I've created a list of all the available constructor options. Hopefully, this will give you an overview of the possibilities for your project. 

[View currencies used by the Steam Community Market](https://github.com/SnaBe/node-steam-market-fetcher/wiki/Currencies). 

[View data formats accepted by the Steam Community API](https://github.com/SnaBe/node-steam-market-fetcher/wiki/Data-formats).

# Initialization
With the module and its dependencies installed and imported, you can initialize your first steam-market-fetcher instance. I've called mine Fetcher, this is how you'll refer to that specific instance.

```js
const Fetcher = new SteamMarketFetcher({
    currency: 'EUR',
    format: 'json'
});
```

You should now have an app.js file that looks something like this. I've chosen the Euro as my currency and I wish to have my price data returned in the JSON format. There are more constructor options you can add to your steam-market-fetcher instance. The options above are not required, but optional, as they have default values if no options are supplied for the constructor. 

```js
const SteamMarketFetcher = require('steam-market-fetcher');

const Fetcher = new SteamMarketFetcher({
    currency: 'EUR', 
    format: 'json' 
});
```

If your app.js looks like above and your steam-market-fetcher instance contains valid constructor options, you've correctly set up the core part of the module. You're now ready to try out some of the [methods](https://github.com/SnaBe/node-steam-market-fetcher/wiki/Methods).
