What can we do before the release of Bugzilla 6.0 in late 2018?

## Site-wide redesign

* [Create & implement new style guide](https://bugzilla.mozilla.org/show_bug.cgi?id=1377977)
* Add dark theme

## Global navigation

* **[SHIPPED]** [UX analysis](https://www.bugzilla.org/bugzilla-ux/global-navigation-analysis/)
* **[SHIPPED]** [Implement compact, fixed header](https://bugzilla.mozilla.org/show_bug.cgi?id=1376826)
* **[SHIPPED]** [Remove footer](https://bugzilla.mozilla.org/show_bug.cgi?id=1420771)
* **[SHIPPED]** [Implement Requests quick look dropdown](https://bugzilla.mozilla.org/show_bug.cgi?id=1428641)
* **[WIP]** [Allow to instantly search recently visited bugs, keywords and components in the quick search bar](https://bugzilla.mozilla.org/show_bug.cgi?id=1472565)
* [Notify unread requests and mark them in the Requests dropdown](https://bugzilla.mozilla.org/show_bug.cgi?id=1471593)
* [Redesign mini login widget](https://bugzilla.mozilla.org/show_bug.cgi?id=1420769)

## Bug detail page

* **[SHIPPED]** [Implement the "new changes since" indicator](https://bugzilla.mozilla.org/show_bug.cgi?id=1469023) using the [`bug_user_last_visit`](https://bmo.readthedocs.io/en/latest/api/core/v1/bug-user-last-visit.html) API method
* **[SHIPPED]** [Give feedback when the Copy Summary button is clicked](https://bugzilla.mozilla.org/show_bug.cgi?id=1470275)
* **[SHIPPED]** [Implement one-click component watching on bug modal and component description pages](https://bugzilla.mozilla.org/show_bug.cgi?id=1472954)
* **[WIP]** [Show image/text attachments inline](https://bugzilla.mozilla.org/show_bug.cgi?id=1472522)
* UX analysis
* Implement 2-column layout like [Xfce's Bugzilla](https://bugzilla.xfce.org/show_bug.cgi?id=12345)
* Auto-scroll down to new comments/changes
* [Implement comment reactions with emoji](https://bugzilla.mozilla.org/show_bug.cgi?id=1421401)

## Bug filing & editing

* **[SHIPPED]** [Modify product selector layout on Browse and Enter Bug pages](https://bugzilla.mozilla.org/show_bug.cgi?id=1419973)
* **[WIP]** [Show number of review/feedback/needinfo in user autocomplete and prevent person from being added if requests are blocked](https://bugzilla.mozilla.org/show_bug.cgi?id=1477931)
* [Show often/recently used products/components on New Bug page](https://bugzilla.mozilla.org/show_bug.cgi?id=1473417)

## Comment editing

* **[SHIPPED]** [Enable emoji support](https://bugzilla.mozilla.org/show_bug.cgi?id=1253535)
* **[WIP]** [Enable Markdown support](https://bugzilla.mozilla.org/show_bug.cgi?id=1456878)
* [Implement text formatting toolbar for comment field](https://bugzilla.mozilla.org/show_bug.cgi?id=1476107)
* [Support easy emoji input like `:+1:` or `:smile:`](https://bugzilla.mozilla.org/show_bug.cgi?id=1474153)
* [Support using user mentions in comments to tag people for needinfo](https://bugzilla.mozilla.org/show_bug.cgi?id=1352571)

## File attaching

* **[SHIPPED]** [Check attachment size client-side for too large files](https://bugzilla.mozilla.org/show_bug.cgi?id=1469333)
* **[WIP]** [Support drag & drop and and copy & paste on the attachment uploader](https://bugzilla.mozilla.org/show_bug.cgi?id=602313)
* [Implement attachment overlay](https://bugzilla.mozilla.org/show_bug.cgi?id=278469) (drag & drop, multiple file support)

## Even more

* **[SHIPPED]** [Reimplement Google Analytics on bugzilla.mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=1379607)
* [Support user name other than email address](https://bugzilla.mozilla.org/show_bug.cgi?id=1372631)
* Implement password generator or requirements checker
* [Provide new favicon](https://bugzilla.mozilla.org/show_bug.cgi?id=1241904)
* Review page titles and social sharing metadata

## Non-product stuff

* Develop UX brief, high-level plan
* Create blog
* Triage UI bugs on Bugzilla
* BMO user survey
* Design Bugzilla API v2