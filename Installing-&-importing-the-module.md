Once you've got an idea for a project that would include the module, you can begin by installing it.

First, you should navigate to your project folder.

`cd C:\path\to\my-project-folder`

In the same command prompt, you can use the `npm i` command to install the module.

`npm i steam-market-fetcher`

After that, you should see a node_modules folder in your project folder. This indicates that the module and its dependencies have successfully been installed. 

To import the module for your project, start by creating a new .js file. I've called mine app.js, you can use your preferred text editor to edit the file. At the top of the app.js file, simply write the line of code below, this will import the module & its required dependencies.

```js
const SteamMarketFetcher = require('steam-market-fetcher');
```

Now that you've imported the module, you can go back to [initializing the module](https://github.com/SnaBe/node-steam-market-fetcher/wiki/Setup#initialization) or work with its [methods](https://github.com/SnaBe/node-steam-market-fetcher/wiki/Methods).