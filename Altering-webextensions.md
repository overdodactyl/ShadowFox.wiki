Some extensions have preferences built into the `about:addon` page that do not use some or all of the default styling set by Firefox.  

Due to this, some compatibility issues may arise (such as Tree Style Tabs), or simply undesirable/ugly appearances (such as Stylus). 

### Workaround:

For each problematic addon that I have run across or have been notified about, there exists a separate `.css` file containing a fix within the directory [webextension-tweaks](https://github.com/overdodactyl/ShadowFox/tree/master/userContent-files/webextension-tweaks).

Each file begins with a line similar to:

```css
@-moz-document url-prefix("moz-extension://32b18bd1-4169-b649-b20a-ebafe1e7e549/") {
```

where the url contains the _Internal UUID_ of the extension.

*_IMPORTANT_*: The Internal UUID of an extension is different on every computer, and you will therefore have to change it for the fix to go into affect.  

### How do I change the Internal UUID for my extension?

* Go to `about:debugging#addons` and look for the corresponding addon of interest.  

* Copy the Internal UUID given

* Replace the ID in the webextension `.css` file with this ID (or in `userContent.css`, depending on how you are using this repo).

### What if there's not a fix for an addon I use?

It's very possible you'll run across a problematic addon that hasn't been fixed yet.  Most fixes do not require much work, and you can use the code already included in this repo as a template.

If you're able to fix the extension yourself, it would be great if you could submit the code so everyone can benefit.

If you're unable to make the necessary changes, please list the addon, a link to it's AMO page, and any relevant screenshots in [this Issue](https://github.com/overdodactyl/ShadowFox/issues/6).



 