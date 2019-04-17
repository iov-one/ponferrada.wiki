## Simple one-time requests

* Message format: JSON<br />
  (see https://stackoverflow.com/questions/8593896/chrome-extension-how-to-pass-arraybuffer-or-blob-from-content-script-to-the-bac; also verified manually)

### Website -> background script

* Receiver (background script): Setup listener via `chrome.runtime.onMessageExternal.addListener()`
* Sender (website): Call `chrome.runtime.sendMessage()` with the extension ID as the first argument
* Limitations: websites must be whitelisted in manifest.json's [externally_connectable](https://developer.chrome.com/apps/manifest/externally_connectable) where at least a second level domain must be specified.

### Background script -> extension

* Receiver (extension): Setup listener via `chrome.runtime.onMessage.addListener()`
* Sender (backround script): Call `chrome.runtime.sendMessage()`