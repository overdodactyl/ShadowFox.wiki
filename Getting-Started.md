[What should I know before I get started?](https://github.com/overdodactyl/ShadowFox/wiki#what-are-userchromecss-and-usercontentcss)
* [What are userChrome.css and userContent.css?](https://github.com/overdodactyl/ShadowFox/wiki#what-are-userchromecss-and-usercontentcss)
* [Where do I place userChrome.css and userContent.css?](https://github.com/overdodactyl/ShadowFox/wiki#where-do-i-place-userchromecss-and-usercontentcss)
  * [How do I find my Firefox profile folder?](https://github.com/overdodactyl/ShadowFox/wiki#how-do-i-find-my-firefox-profile-folder)

[How do I install and/or modify ShadowFox?](https://github.com/overdodactyl/ShadowFox/wiki#how-do-i-install-shadowfox)
  * [I just want to use ShadowFox as-is.  No customization, no command line programs.](https://github.com/overdodactyl/ShadowFox/wiki#i-just-want-to-use-shadowfox-as-is--no-customization-no-command-line-programs)
  * [I want to be able to customize ShadowFox: I do not want to use everything in this repository, or I want to make significant modifications to certain files.](https://github.com/overdodactyl/ShadowFox/wiki#i-want-to-be-able-to-customize-shadowfox-i-do-not-want-to-use-everything-in-this-repository-or-i-want-to-make-significant-modifications-to-certain-files)
    * [Cloning the Repository](https://github.com/overdodactyl/ShadowFox/wiki#cloning-the-repository)
    * [Modifying ShadowFox Files](https://github.com/overdodactyl/ShadowFox/wiki#modifying-shadowfox-files)
    * [`userChrome_imports.css` and `userContent_imports.css`](https://github.com/overdodactyl/ShadowFox/wiki#userchrome_importscss-and-usercontent_importscss)
    * [Using gulp](https://github.com/overdodactyl/ShadowFox/wiki#using-gulp)



## What should I know before I get started?

### What are userChrome.css and userContent.css?

In short, `userChrome.css` and `userContent.css` are style sheets that can alter the appearance (but not function) of Firefox's user interface (UI) and webpages, respectively.  

Due to limitations in available API's, webextensions currently cannot alter the UI with the same freedom `userChrome.css` can.

Similarly, webextensions are not granted access to some webpages, such as those hard coded into Firefox (e.g. `about:` pages) and the addon store.  `userContent.css` therefore must be used to stlye these pages.

**Helpful Links**

[userChrome.org](https://www.userchrome.org/what-is-userchrome-css.html) - a more detailed look at what userChrome.css is, how to alter it, and a collection of resources.  

### Where do I place userChrome.css and userContent.css?

Both files must reside inside a folder titled `chrome` (case sensitive) within your Firefox profile directory.  The `chrome` folder does not exist by default, so if you don't see it, you will have to create it yourself.

* [Profiles - Where Firefox stores your bookmarks, passwords and other user data](https://support.mozilla.org/en-US/kb/profiles-where-firefox-stores-user-data)

#### How do I find my Firefox profile folder?

* Visit `about:support` by entering this address in the url bar.

* Scroll down to `Application Basics`.

* In the `Profile Folder` section, click the button that says "Open Folder", "Show in Finder" or "Open Directory" (OS dependent).

On Windows and Linux, this should take you directly to your profile directory.  On a Mac, this will take you to a list of Firefox profiles, with the one you want highlighted. In this case, double click that folder to open it.


## How do I install ShadowFox?

ShadowFox is designed to be modular so that you, the user, can decide what tweaks are used on your profile.  The degree to which you wish to customize ShadowFox, your willingness to use command line programs and, unfortunately, your operating system, will all play into your approach to installation.

### I just want to use ShadowFox as-is.  No customization, no command line programs.

If this describes your use-case, you can simply download [`userChrome.css`](https://github.com/overdodactyl/ShadowFox/blob/master/userChrome.css) and [`userContent.css`](https://github.com/overdodactyl/ShadowFox/blob/master/userContent.css) from the root directory.  These two files contain all tweaks made in the repository and can be placed inside your `chrome` folder.  

Alternatively, you could download `chrome.zip` from the latest [release](https://github.com/overdodactyl/ShadowFox/blob/master/userContent.css), unzip it, and move the resulting folder to your profile directory.  Please be aware, however, that the releases will not always contain the latest updates and is more used to mark significant changes to the repository.

### I want to be able to customize ShadowFox: I do not want to use everything in this repository, or I want to make significant modifications to certain files.

If this is your use-case, I would highly recommend the use of [git](https://git-scm.com/) - a widely used, open-source, version control system. `git` is easy to learn and there are numerous resources and tutorials available on-line.

This type of user is also likely to have other userChrome/Content modifications.  As such, it may be best to isolate ShadowFox in it's own directory within your `chrome` folder and append a single `@import` statement at the top of your existing `userChrome.css` and `userContent.css` files.  


#### Cloning the Repository

```bash
# Move to the chrome directory within your Firefox profile
cd path_to_profile/chrome

# Clone this repository to a folder titled ShadowFox
git clone https://github.com/overdodactyl/ShadowFox ShadowFox

```

#### Modifying ShadowFox Files

ShadowFox is designed with modularity in mind.  Each tweak is contained within it's own file.  The basic project structure is shown below:

* `userChrome-files`: contains all userChrome tweaks
* `userContent-files`: contains all userContent tweaks
  * `about_pages`: files corresponding to `about:` about pages
  * `webextension-tweaks`: files corresponding to webextensions
  * `webpages`: files for webpages

If you are going to modify ShadowFox files, I recommend making changes to these corresponding files.

#### `userChrome_imports.css` and `userContent_imports.css`

Within the root directory of the repository, their exists [`userChrome_imports.css`](https://github.com/overdodactyl/ShadowFox/blob/master/userChrome_imports.css) and [`userContent_imports.css`](https://github.com/overdodactyl/ShadowFox/blob/master/userContent_imports.css).

As opposed to `userChrome.css` and `userContent.css`, these files simply contain `@import` statements for all the tweaks in the repository.  This can therefore be used to prevent specific tweaks from being used (by deleting or commenting out the corresponding lines), or to load any changes you have made to the repository.  

If you used the methods suggested above, you will want to add

`@import "ShadowFox/userChrome_imports.css";`

to the top of your `userChrome.css` file located directly in you `chrome` folder.  Similarly,

`@import "ShadowFox/userContent_imports.css";` to the top of your `userContent.css` file located directly in you `chrome` folder.

**_Important:_**: A current [bug](https://bugzilla.mozilla.org/show_bug.cgi?id=1416184) in Firefox prevents the proper use of `@import` statements for some Linux users.  If this is the case, you will have to use `gulp` to concatenate `.css` after any modifications made or to specify which tweaks are used. Please see below.

Other users may be interested in using gulp as well as having a single `userChrome/Content.css` file may result in a [slightly faster loading time](https://stackoverflow.com/questions/10036977/best-way-to-include-css-why-use-import/10037064#10037064).

#### Using gulp

1. Install [node.js](https://nodejs.org/en/download/)

2. [Clone this repository](https://help.github.com/articles/cloning-a-repository/)
    * `git clone https://github.com/overdodactyl/ShadowFox`

3. Install the Gulp CLI
    * `npm install -g gulp-cli`

4. Install [gulp](https://github.com/gulpjs/gulp) and [gulp-concat-css](https://github.com/mariocasciaro/gulp-concat-css)
    * `npm install --save-dev gulp gulp-concat-css`

5. Run a gulp task predefined in `gulpfile.js`, or create your own.
    * ex: `gulp userContent_all`
    * The following task writes `color_variables.css`, `all_about_pages.css` and all css files in the `userContent-files` directory, _in that order_, to a file called `userContent.css` in the root directory.  

```js
/* Add everything to userContent */
gulp.task('userContent_all', function() {
  return gulp.src(['color_variables.css', 'userContent-files/all_about_pages.css', 'userContent-files/*/*.css'])
    .pipe(concatCss('userContent.css'))
    .pipe(gulp.dest('.'));
});
```

### Restart your broswer

After any modifications to your `chrome` folder are made, make sure to restart Firefox for any changes to go into effect.

## Troubleshooting

If you have gone through the steps outlined above, upon restarting your browser, you should see modifications made by ShadowFox go into effect.  Listed below are some of the most common problems I have seen people run into; please make sure none of these are happening in your case before opening a new issue.  

### Location of `chrome` directory

Please refer to the [Where do I place userChrome.css and userContent.css?](https://github.com/overdodactyl/ShadowFox/wiki#where-do-i-place-userchromecss-and-usercontentcss) section.  If accessing your profile from `about:profiles`, make sure you choose the `root directory` option, not the  `local directory` one.

### Directory and file names

The name of the `chrome` folder as well as `userChrome.css` and `userContent.css` are need to be exact - both spelling and capitalization.  

### Empty files

Open up `userChrome.css` and `userContent.css` and make sure they have content in them.  Multiple users have reported downloading issues that have caused the two files to be empty.


### File types

If you are copying and pasting the contents of `userChrome/Content.css`, make sure you are using the right file type.  On multiple occassions, I have seen users have a file end in `.css`, but the actual file type was a text document.  
