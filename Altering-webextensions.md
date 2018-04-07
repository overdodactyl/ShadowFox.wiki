Webextensions are the largest obstacle when it comes to creating a universal dark theme because (1) there are hundreds, if not thousands, of webextensions that are commonly used, (2) they utilize their own custom styling for popups, and (3) they may use only some, or none, of Firefox's default styling in `about:addons`, leading to unreadable text or ugly designs.  Nevertheless, it is the goal of ShadowFox to style commonly used addons and fix any compatibility issues that arise.

Please refer to the list below to see which extensions have already been styled.


* Brief
* Cookie AutoDelete
* Dark Mode
* Decentraleyes
* HTTPS Everywhere
* Multi-Account Containers
* Multiple Tabs Handler
* Near URL
* NoScript
* Pocket
* Request Control
* Skip Redirect
* Smart HTTPS
* Smart Referer
* Stylus*
* Tab Suspender
* Tree Style Tab
* Tridactyl
* uBlock Origin
* uBO-Scope
* uMatrix
* Vim Vixen
* Violentmonkey

Alterations to webextensions can be found either in `userContent.css` or in their corresponding file within the [webextension-tweaks](https://github.com/overdodactyl/ShadowFox/tree/master/userContent-files/webextension-tweaks) directory.

Each change begins with a line similar to:

```css
@-moz-document url-prefix("moz-extension://ublock_origin_UUID/") {
```

where `ublock_origin_UUID` is a placeholder for the internal UUID of your extension.

**_IMPORTANT_**: The Internal UUID of an extension is different for every install, and you will therefore have to change it for the fix to go into affect.

#### How do I change the Internal UUID for my extension?

#### Option 1: Using the updater Scripts

* See [here](https://github.com/overdodactyl/ShadowFox/wiki/Scripts#extensions-and-customization) for complete documentation.

#### Option 2: Manually changing UUIDs

* Go to `about:debugging#addons` and look for the corresponding addon of interest.  

* Copy the Internal UUID given

* Replace the ID in the webextension `.css` file with this ID (or in `userContent.css`, depending on how you are using this repo).

## userstyles.org

In the case of Stylus, you can simply use the style hosted on userstyles.org ([link](https://userstyles.org/styles/153739/stylus-dark-shadowfox)).  Visit the provided link and click on "Install with Stylish".

## Unstyled extensions, compatibility issues, or problems with current styles


There are a lot of addons out there, and I do not actively use all the ones styled by ShadowFox.  As such, it's very possible you'll run across an extension that has not been styled, has compatibility issues, or was once styled but is not complete.    

Before submitting a request or reporting an issue, please try to style the addon yourself. Most do not require much work, and you can use the code already included in this repo as a template.  If you're able to fix the extension yourself, or improve on one, it would be great if you could submit the code so everyone can benefit.

If you're unable to make the necessary changes, please do the following:

* Visit the [Issues](https://github.com/overdodactyl/ShadowFox/issues) page

* Look to see if an issue for your addon already exists.

    * If it does, feel free to add a comment (with an unidentified problem, a fix, or a simple "I'd like to see this extension styled to")

    * If not, please open a new issue: **_one extension per issue_**.  In the issue, list the addon, a link to it's AMO page, and any relevant screenshots or info.  
