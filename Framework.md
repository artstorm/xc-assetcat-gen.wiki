How to use the framework directly without going through the [Xcode Asset Catalog Generator](https://github.com/artstorm/xcode-asset-catalog-generator) starter project.

Install the tool per project in dedicated folder.

In the folder, create a `package.json` file with this content:

```json
{
  "scripts": {
    "dev": "node index.js",
    "prod": "node index.js"
  },
  "dependencies": {
    "xc-assetcat-gen": "0.0.2"
  }
}
```

And then install the generator:

```sh
npm install
```

In the installation folder, also add an `index.js` file with this content:

```js
const config = require("./config");
const Generator = require("xc-assetcat-gen");

this.config = {
  source_images_root: config.source_images_root,
  asset_catalog_root: config.asset_catalog_root,
  author: config.author
};

const parser = new Generator.Parser(config.assets);
parser.parse();
````

## Config

In the tool's installation folder, create a `config.js` file with this content:

```js
const { Enums } = require("xc-assetcat-gen");

// Enums
const Idiom = Enums.Idiom;
const Scale = Enums.Scale;
const Type = Enums.Type;

module.exports = {
  // Root paths for input and output of assets
  source_images_root: "/Path/To/Game/Source/Art",
  asset_catalog_root: "/Path/To/Game/Asset/Catalog/Assets.xcassets",

  // Author of asset catalog.
  author: "com.bitbebop",

  assets: [
    // Array of assets... 
  ]
};
```

Then fill the `assets` array with the generation specification from the source art.