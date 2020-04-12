# Pre-setup
Before continuing, you should have [installed and imported the module](https://github.com/SnaBe/node-steam-market-fetcher/wiki/Installing-&-importing-the-module) to your project folder/file. 

You should also decide on which currency you wish Steam to return pricing data. Along with that, you also have to option to choose in what data format the data should be returned. If you are unsure what currency or data format is available,  I've created a list of all the available options. Hopefully, this will give you an overview of the possibilities for your project. [View currencies used by the Steam Community Market](). [View data formats accepted by the Steam Community API]()

# Initialization
With the module and its dependencies installed and imported, you can initialize your first steam-market-fetcher instance. I've called mine Fetcher, this is how you'll refer to that specific instance.

```js
const Fetcher = new SteamMarketFetcher({
    currency: 'EUR',
    format: 'json'
});
```