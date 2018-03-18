Webextensions are the largest obstacle when it comes to creating a universal dark theme because (1) there are hundreds, if not thousands, of webextensions that are commonly used, (2) they utilize their own custom styling for popups, and (3) they may use only some, or none, of Firefox's default styling in `about:addons`, leading to unreadable text or ugly designs.  Nevertheless, it is the goal of ShadowFox to style commonly used addons and fix any compatibility issues that arise.

Please refer to the table below to see which extensions have already been styled and the method utilized.

| webextension | `userContent.css` file | code to add to webextension settings | userstyles.org |
| :---         |     :---:      |     :---:      |     :---:      |
| Brief   | X     | X    |     |
| Cookie AutoDelete   | X     |     |     |
| Dark Mode   | X     |     |     |
| Decentraleyes   | X     |     |     |
| HTTPSEverywhere  | X     |     |     |
| Multi-Account Containers   | X     |     |     |
| Multiple Tabs Handler   | X     |     |     |
| Neat URL   | X     |     |     |
| NoScript   | X     |     |     |
| Pocket   | X     |     |     |
| Request Control   | X     |     |     |
| Skip Redirect   | X     |     |     |
| Smart HTTPS   | X     |     |     |
| Stylus   |      |     |[userstyles.org](https://userstyles.org/styles/153739/stylus-dark-shadowfox), [GitHub Repo](https://github.com/overdodactyl/Stylus-Dark)     |
| Tab Suspender   | X     |     |     |
| Tree Style Tab   | X     | X    |     |
| uBlock Origin   | X     |     |     |
| uBO-Scope   | X     |     |     |
| uMatrix   | X     |     |     |
| Vim Vixen   | X     |     |     |
| Violentmonkey   |      |  X   |     | |

## `userContent.css` file

For the majority of webextensions, the only way to modify them is through `userContent.css`.  For each addon with an `X` in the  `userContent.css file` category in the table above, there exists a corresponding file in the directory [webextension-tweaks](https://github.com/overdodactyl/ShadowFox/tree/master/userContent-files/webextension-tweaks).

Each file begins with a line similar to:

```css
@-moz-document url-prefix("moz-extension://32b18bd1-4169-b649-b20a-ebafe1e7e549/") {
```

where the url contains the _Internal UUID_ of the extension.

**_IMPORTANT_**: The Internal UUID of an extension is different for every install, and you will therefore have to change it for the fix to go into affect.  

#### How do I change the Internal UUID for my extension?

* Go to `about:debugging#addons` and look for the corresponding addon of interest.  

* Copy the Internal UUID given

* Replace the ID in the webextension `.css` file with this ID (or in `userContent.css`, depending on how you are using this repo).

## code to add to webextension settings

Some webextensions have the ability to add custom css into their settings page.  In such cases, you may wish to simply use `@import` statements rather than copying/pasting code.  The benefit to this is you won't have to manually update anything.  The downsides are (1) a connection to GitHub needs to be made, meaning you may get a "white flash" the first time you view an extension after restarting FF while the css is loaded.  Tweaks for these extensions can be found [here](https://github.com/overdodactyl/ShadowFox/tree/master/webextensions).  

 GitHub doesn't serve their files in the proper format to be directly imported, so you have to use RawGit instead.  Listed below are some example `@import` statements.

 ```css
 @import url("https://rawgit.com/overdodactyl/ShadowFox/master/css/webextensions/violentmonkey.css");

 @import url("https://rawgit.com/overdodactyl/ShadowFox/master/css/webextensions/treestyletabs.css");

 @import url("https://rawgit.com/overdodactyl/ShadowFox/master/css/webextensions/brief.css");
```

## userstyles.org

In the case of Stylus, you can simply use the corresponding style hosted on userstyles.org.  Visit the provided link and click on "Install with Stylish".

## Unstyled extensions, compatibility issues, or problems with current styles


There are a lot of addons out there, and I do not actively use all the ones styled by ShadowFox.  As such, it's very possible you'll run across an extension that has not been styled, has compatibility issues, or was once styled but is not complete.    

Before submitting a request or reporting an issue, please try to style the addon yourself. Most do not require much work, and you can use the code already included in this repo as a template.  If you're able to fix the extension yourself, or improve on one, it would be great if you could submit the code so everyone can benefit.

If you're unable to make the necessary changes, please do the following:

* Visit the [Issues](https://github.com/overdodactyl/ShadowFox/issues) page

* Look to see if an issue for your addon already exists.

    * If it does, feel free to add a comment (with an unidentified problem, a fix, or a simple "I'd like to see this extension styled to")

    * If not, please open a new issue: **_one extension per issue_**.  In the issue, list the addon, a link to it's AMO page, and any relevant screenshots or info.  
