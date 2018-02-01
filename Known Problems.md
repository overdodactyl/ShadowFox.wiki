## Firefox Bugs

### Complete styling of webextensions

**Problem:**  Some elements in a webextension's popup may not be styled when `extensions.webextensions.remote` is set to `true`.

**Effected OS:** Windows

**Effected webextensions:** uBlock Origin and uMatrix

**Bugzilla**: [Bug 1431962](https://bugzilla.mozilla.org/show_bug.cgi?id=1431962) (RESOLVED WONTFIX)

**ShadowFox Issue:** [#58](https://github.com/overdodactyl/ShadowFox/issues/58)

**Workarounds:**  
- Manually altering the webextensions source code
- Setting `extensions.webextensions.remote` to `false`

### Import statements not working

**Problem:** Styling doesn't go into affect when using `@import` statements in `userContent.css`.

**Effected OS:** Linux

**Bugzilla:** [Bug 1416184](https://bugzilla.mozilla.org/show_bug.cgi?id=1416184) (P3, UNCONFIRMED), [1386404](https://bugzilla.mozilla.org/show_bug.cgi?id=1386404) (P2, NEW)

**Workarounds**:
- Use either the complete version of `userContent.css` or run a gulp task (see [Modifying ShadowFox Files](https://github.com/overdodactyl/ShadowFox/wiki/Getting-Started#modifying-shadowfox-files)).

### Styling for specific OS's not going into effect

**Problem:** some `@media` rules get ignored, meaning tweaks designed specifically for some operating systems don't go into effect

**Effected OS:** Windows

**Bugzilla:** [Bug 1418963](https://bugzilla.mozilla.org/show_bug.cgi?id=1418963) (RESOLVED FIXED for Firefox 59)

**Workarounds**:

- Use FF 59+ (available through the Beta and Nightly channels - 59 reaches stable on March 13, 2018)
