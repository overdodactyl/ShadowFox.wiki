When ShadowFox is installed via the updater scripts, all files generated can be found in the `chrome` directory within your Firefox profile.  

If you have no personal tweaks and have no intention on re-installing ShadowFox, you can simply delete the entire `chrome` folder along with the updater script.  

Otherwise, you may want to be a little more selective about what files and folders you delete.  Some things to consider:

* Every time you update ShadowFox (including the initial installation), all `user*.css` files are backed up in the directory `chrome/chrome_backups`.

* Any personal tweaks you included and any internal UUIDs values you stored for webextesnions should be contained within the directory `ShadowFox_customization`.

* If you want to keep any of the above files, consider deleting just `userChrome.css` and `userContent.css`.
