In order to add new chain IDs to a certain environment (`development`, `staging`, or `production`), the file `packages/bierzo-wallet/src/config/<environment>.json` needs to be edited.

That file has a top level property called `supportedChains`, which is an array of the chains the wallet supports, as its name implies. This property should contain chains from `chains` property as well.

In order to add a new chain ID, a new JSON object with the `chainID` and `name` properties may be added like so:
```json
"supportedChains": [
    /*
    Other supported chains
    */
    // The chain that will be added:
    { "chainId": "bip122-000000000019d6689c085ae165831e93", "name": "Bitcoin" },
  ],
```