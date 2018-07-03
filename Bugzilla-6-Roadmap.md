What can we do before the release of Bugzilla 6.0 in late 2018?

## Global navigation

- [x] [UX analysis](https://kyoshino.github.io/bugzilla-ux/global-navigation-analysis/)
- [x] [Implement compact, fixed header](https://bugzilla.mozilla.org/show_bug.cgi?id=1376826)
- [x] [Remove footer](https://bugzilla.mozilla.org/show_bug.cgi?id=1420771)
- [x] [Implement Requests quick look dropdown](https://bugzilla.mozilla.org/show_bug.cgi?id=1428641)
    - [ ] [Mark unread requests in the Requests dropdown](https://bugzilla.mozilla.org/show_bug.cgi?id=1471593)
- [ ] **[WIP]** [Allow to instantly search recently visited bugs, keywords and components in the quick search bar](https://bugzilla.mozilla.org/show_bug.cgi?id=1472565)
- [ ] [Redesign mini login widget](https://bugzilla.mozilla.org/show_bug.cgi?id=1420769)

## Site-wide redesign

- [ ] [Create & implement new style guide](https://bugzilla.mozilla.org/show_bug.cgi?id=1377977)
- [ ] Implement responsive design (basic mobile support; more optimizations to follow)
- [ ] Add dark theme

## Bug detail page

- [ ] UX analysis
- [ ] Implement 2-column layout like [Xfce's Bugzilla](https://bugzilla.xfce.org/show_bug.cgi?id=12345)
- [x] [Implement the "new changes since" indicator](https://bugzilla.mozilla.org/show_bug.cgi?id=1469023) using the [`bug_user_last_visit`](https://bmo.readthedocs.io/en/latest/api/core/v1/bug-user-last-visit.html) API method
    - [ ] Auto-scroll down to these new comments/changes
- [ ] **[WIP]** [Enable Markdown support](https://bugzilla.mozilla.org/show_bug.cgi?id=1456878)
    - [ ] Implement Markdown editor (format toolbar) as seen in [BzDeck](https://twitter.com/BzDeck/status/728299177986408448)
- [ ] **[WIP]** [Enable emoji support](https://bugzilla.mozilla.org/show_bug.cgi?id=1253535)
- [ ] [Implement comment reactions with emoji](https://bugzilla.mozilla.org/show_bug.cgi?id=1421401)
- [ ] [Implement attachment overlay](https://bugzilla.mozilla.org/show_bug.cgi?id=278469) (drag & drop, multiple file support)
- [ ] **[WIP]** [Show image/text attachments inline](https://bugzilla.mozilla.org/show_bug.cgi?id=1472522)
- [x] [Give feedback when the Copy Summary button is clicked](https://bugzilla.mozilla.org/show_bug.cgi?id=1470275)

## Misc.

- [x] [Reimplement Google Analytics on bugzilla.mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=1379607)
- [x] [Modify product selector layout on Browse and Enter Bug pages](https://bugzilla.mozilla.org/show_bug.cgi?id=1419973)
- [x] [Check attachment size client-side for too large files](https://bugzilla.mozilla.org/show_bug.cgi?id=1469333)
- [ ] **[WIP]** [Support drag & drop and and copy & paste on the attachment uploader](https://bugzilla.mozilla.org/show_bug.cgi?id=602313)
- [ ] Implement password generator or requirements checker
- [ ] [Provide new favicon](https://bugzilla.mozilla.org/show_bug.cgi?id=1241904)

## Non-product stuff

- [ ] Develop UX brief, high-level plan
- [ ] Create blog
- [ ] Triage UI bugs on Bugzilla
- [ ] Design Bugzilla API v2