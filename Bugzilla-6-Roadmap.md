What can we do before the release of Bugzilla 6.0 in late 2019?

Note: **SHIPPED** = available on bugzilla.mozilla.org, which will be the base of Bugzilla 6

## Site-wide redesign

* **[SHIPPED]** [Implement initial version of post-Sandstone theme including Dark Mode](https://bugzilla.mozilla.org/show_bug.cgi?id=1377977)

## Global navigation

* **[DONE]** [UX analysis](https://www.bugzilla.org/bugzilla-ux/global-navigation-analysis/)
* **[SHIPPED]** [Implement compact, fixed header](https://bugzilla.mozilla.org/show_bug.cgi?id=1376826)
* **[SHIPPED]** [Remove footer](https://bugzilla.mozilla.org/show_bug.cgi?id=1420771)
* **[SHIPPED]** [Implement Requests quick look dropdown](https://bugzilla.mozilla.org/show_bug.cgi?id=1428641)
* **[UNDER REVIEW]** [Allow to instantly search recently visited bugs, keywords and components in the quick search bar](https://bugzilla.mozilla.org/show_bug.cgi?id=1472565)
* [Notify unread requests and mark them in the Requests dropdown](https://bugzilla.mozilla.org/show_bug.cgi?id=1471593)
* [Redesign mini login widget](https://bugzilla.mozilla.org/show_bug.cgi?id=1420769)

## Bug detail page

* **[SHIPPED]** [Implement the "new changes since" indicator](https://bugzilla.mozilla.org/show_bug.cgi?id=1469023) using the [`bug_user_last_visit`](https://bmo.readthedocs.io/en/latest/api/core/v1/bug-user-last-visit.html) API method
* **[SHIPPED]** [Give feedback when the Copy Summary button is clicked](https://bugzilla.mozilla.org/show_bug.cgi?id=1470275)
* **[SHIPPED]** [Show image/text attachments inline](https://bugzilla.mozilla.org/show_bug.cgi?id=1472522)
* [Adjust modal bug page layout to introduce fixed header and 2-column layout](https://bugzilla.mozilla.org/show_bug.cgi?id=1330451)
* [Automatically scroll down to new changes/comments](https://bugzilla.mozilla.org/show_bug.cgi?id=1534087)

## Bug filing & editing

* **[SHIPPED]** [Modify product selector layout on Browse and Enter Bug pages](https://bugzilla.mozilla.org/show_bug.cgi?id=1419973)
* **[SHIPPED]** [Show often/recently used products/components on New Bug page](https://bugzilla.mozilla.org/show_bug.cgi?id=1473417)
* **[SHIPPED]** [Insert form widgets for approval flag requests instead of free-form comment text](https://bugzilla.mozilla.org/show_bug.cgi?id=1489718)
* **[SHIPPED]** [Add Ctrl/Cmd+Enter keyboard shortcut to submit form](https://bugzilla.mozilla.org/show_bug.cgi?id=1009716)
* **[SHIPPED]** [Show number of review/feedback/needinfo in user autocomplete and prevent person from being added if requests are blocked](https://bugzilla.mozilla.org/show_bug.cgi?id=1477931)
* **[WIP]** [Improve flag UI by using buttons instead of dropdown list](https://bugzilla.mozilla.org/show_bug.cgi?id=1489808)

## Comment editing

* **[SHIPPED]** [Enable emoji support](https://bugzilla.mozilla.org/show_bug.cgi?id=1253535)
* **[SHIPPED]** [Allow users in editbugs group to edit comments](https://bugzilla.mozilla.org/show_bug.cgi?id=1484477)
* **[SHIPPED]** [Enable Markdown support](https://bugzilla.mozilla.org/show_bug.cgi?id=1456878)
* **[WIP]** [Implement new Markdown editor widget with text formatting toolbar and keyboard shortcuts](https://bugzilla.mozilla.org/show_bug.cgi?id=1476107)

## File attaching

* **[SHIPPED]** [Check attachment size client-side for too large files](https://bugzilla.mozilla.org/show_bug.cgi?id=1469333)
* **[SHIPPED]** [Support drag & drop and and copy & paste on the attachment uploader](https://bugzilla.mozilla.org/show_bug.cgi?id=602313)

## Advanced Search page

* **[SHIPPED]** [Bug 1543700 - Reimplememt Custom Search UI on Advanced Search page](https://bugzilla.mozilla.org/show_bug.cgi?id=1543700)

## Search results page

* **[DONE]** [UX analysis](https://bugzilla.mozilla.org/show_bug.cgi?id=1525037)
* **[WIP]** Modernization
    * Ajaxify results loader
    * Ajaxify column customizability (use [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) instead of cookies)
    * **[WIP]** [Re-implement bug list navigation with local storage](https://bugzilla.mozilla.org/show_bug.cgi?id=1496879)
* Enhancements
    * Provide a quick filter
        * Open, Closed, All
        * Time range (returning recent bugs by default, maybe 1 or 2 years?)
        * [Bug type](https://bugzilla.mozilla.org/show_bug.cgi?id=1522341): defect, enhancement or task
    * Reorganize alternate formats, saved search, etc. as a toolbar
    * Make table header fixed
    * Implement simple list for mobile as well as Detail View that can be switched from the traditional tabular List View (as seen in [BzDeck](https://github.com/bzdeck/bzdeck/wiki), [Buggy](https://www.peterbe.com/plog/buggy) and JIRA)
    * [Highlight bugs with new changes/comments on search results](https://bugzilla.mozilla.org/show_bug.cgi?id=1472450)
    * [Implement bulk edit mode](https://bugzilla.mozilla.org/show_bug.cgi?id=1531859), which will replace the separate **Change Several Bugs At Once** page

## Even more

* **[SHIPPED]** [Reimplement Google Analytics on bugzilla.mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=1379607)
* **[SHIPPED]** [Implement one-click component watching](https://bugzilla.mozilla.org/show_bug.cgi?id=1472954)
* [Support user name other than email address](https://bugzilla.mozilla.org/show_bug.cgi?id=1372631)
* [Provide new favicon](https://bugzilla.mozilla.org/show_bug.cgi?id=1241904)
