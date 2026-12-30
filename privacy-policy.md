# Privacy Policy for PixelPlumb

Effective date: December 30, 2026

PixelPlumb is a Chrome extension that overlays design images on a web page and compares them with the rendered pixels. It works on your device. The developer does not receive your designs, screenshots, or information about the pages you visit.

## What the extension handles

| Data | Why | Where it is kept |
|---|---|---|
| Design images you add, with their file names and sizes | To show them as layers and compare them | In the extension's storage in your browser, until you remove them |
| Layer settings (position, scale, opacity, blend mode, order, tolerance) | To restore your work | In the extension's storage in your browser |
| Address of the current tab | To show which site is selected and check that the page can be used | Read when needed. While layers are shown, the site's address and the tab number are kept in session storage, which Chrome clears when the browser closes. For local files this address includes the file path |
| Screenshot of the visible part of the page | To calculate the pixel difference after you press Compare | In memory only, during the comparison. It is not saved |
| Difference heatmap | To show mismatched pixels on the page | In memory only, until it is cleared or the page is closed |

While layers are unlocked and the extension window is open, the extension responds to dragging, arrow keys, and Alt+wheel on the page in order to move layers and change their opacity. It does not record what you type or click.

## Network requests

The extension makes a network request only when you add an image by URL. The image is downloaded directly from the address you provide. As with any download, that server can see your IP address and standard request information. The extension does not send cookies or the address of the page you are viewing with this request.

## Sharing

The extension does not send your data to the developer or sell it, and it does not share it with third parties. It contains no analytics, advertising, or tracking. The only outside party contacted is the server of an image URL that you choose to add.

Layers are displayed inside the page you are working on. They are placed in a closed container, so the page's scripts cannot read the images in the normal way, although a page can detect that a layer is present.

## Deleting your data

Remove a design in the extension window to delete its image and settings. Uninstalling the extension deletes all of its stored data.

## Limited Use

The use of information received from Google APIs will adhere to the Chrome Web Store User Data Policy, including the Limited Use requirements.

## Changes

If the extension starts handling data differently, this policy will be updated before the change is released, and the effective date will change.

## Contact

Questions and requests: [https://github.com/askomarov/pixelplumb/issues](https://github.com/askomarov/pixelplumb/issues). Issues are public, so please do not include personal data.
