Coming (hopefully) 2019. Triage needed.

## Site-wide enhancements

* Refine UI design with new custom icons
* Basic mobile support
* [Show user hovercards](https://bugzilla.mozilla.org/show_bug.cgi?id=1146763)
* [Show bug hovercards](https://bugzilla.mozilla.org/show_bug.cgi?id=1497877)

## Bug detail page

* UX analysis
* Implement 2-column layout like [Xfce's Bugzilla](https://bugzilla.xfce.org/show_bug.cgi?id=12345)
* Auto-scroll down to new comments/changes
* Real time updates (avoid mid-air collisions)
    * [Bugzfeed](https://mrcote.info/blog/2014/04/04/bugzfeed-bugzilla-push-notifications/) was based on WebSockets which doesn’t work with HTTP/2
    * [Web Push](https://developer.mozilla.org/en-US/docs/Web/API/Push_API) is not supported in [Mojolicious](https://bugzilla.mozilla.org/show_bug.cgi?id=1455495) yet, but [server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events) can be used instead
* Ajaxify comment posting 
* Bug tags replacing keywords
* [Show bug references inline (auto linking whenever a comment is posted) like GitHub issues](https://bugzilla.mozilla.org/show_bug.cgi?id=1501333)
* Use syntax highlighting for patches
* [Implement attachment overlay](https://bugzilla.mozilla.org/show_bug.cgi?id=278469) (drag & drop, multiple file support)
* [Implement comment reactions with emoji](https://bugzilla.mozilla.org/show_bug.cgi?id=1421401)

## New bug page

* UX analysis
* Merge enhancements from the [new-bug page](https://bugzilla.mozilla.org/new-bug)

## Comment editing

* [Support easy emoji input like `:+1:` or `:smile:`](https://bugzilla.mozilla.org/show_bug.cgi?id=1474153)
* [Support using user mentions in comments to tag people for needinfo](https://bugzilla.mozilla.org/show_bug.cgi?id=1352571)

## Advanced search page

* UX analysis

## Search results page

* [UX analysis](https://docs.google.com/document/d/19roGZ3ehD-EoYwhAl0ffNLPzuzXUGWoUGifWFNRK2AA/edit)
* Modernization
    * Ajaxify results loader
    * Ajaxify column customizability (use [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) instead of cookies)
    * [Re-implement bug list navigation with local storage](https://bugzilla.mozilla.org/show_bug.cgi?id=1496879)
* Enhancements
    * Provide a quick filter
        * Open, Closed, All
        * Time range (returning recent bugs by default, maybe 1 or 2 years?)
        * [Bug type](https://bugzilla.mozilla.org/show_bug.cgi?id=1522341): defect, enhancement or task
    * Reorganize alternate formats, saved search, etc. as a toolbar
    * Make table header fixed
    * Implement simple list for mobile as well as Detail View that can be switched from the traditional tabular List View (as seen in [BzDeck](https://github.com/bzdeck/bzdeck/wiki), [Buggy](https://www.peterbe.com/plog/buggy) and JIRA)
    * [Highlight bugs with new changes/comments on search results](https://bugzilla.mozilla.org/show_bug.cgi?id=1472450)
    * Implement bulk edit mode, which will replace the separate **Change Several Bugs At Once** page

## Home page

* Personalized inbox like BzDeck
    * The initial implementation can just be a bug list taken from My Dashboard plus an `<iframe>` showing header-less bug page

## Preferences page

* UX analysis

## Better tools

* [Enhanced quick search bar](https://bugzilla.mozilla.org/show_bug.cgi?id=1376836)
* Kanban board
    * Make it easier to manage bugs in particular products
* Redesign profile page
    * Add contribution graph like GitHub
* Product/component dashboards
    * Replace the current component description pages
    * Show open/closed bug charts, top contributors, recent bugs

## Integrations

* Bugzilla GraphQL API v1
* [GitHub integration](https://bugzilla.mozilla.org/show_bug.cgi?id=1496895)
    * [Webhook](https://developer.github.com/webhooks/) support: Automatically attach pull request links and close bugs without a 3rd party bot
    * Migration support: Requires [multiple assignees](https://bugzilla.mozilla.org/show_bug.cgi?id=1501114), reviewers field etc. so Bugzilla will be compatible with GitHub
    * and more...
* Slack integration

## Even more

* Research and optimize the onboarding experience, for both Mozilla employees and contributors
    * Talk to Mozilla’s internal teams handling these areas (stakeholder interviews)
    * Implement password generator or requirements checker
    * Add support for Google and Firefox accounts?
    * Create an entire customer journey map
* Organize scattered documents/help on Wiki ([BMO](https://wiki.mozilla.org/BMO) & [upstream](https://wiki.mozilla.org/Bugzilla)), Read the Docs ([BMO](https://bmo.readthedocs.io/en/latest/) & [upstream](https://bugzilla.readthedocs.io/en/latest/)), in-product pages
* Review page titles and social sharing metadata
* Review [status, resolution (bug life cycle)](https://twitter.com/BugzillaUX/status/1045876852919742464) and other fields
* More ideas from [BzDeck](https://github.com/bzdeck/bzdeck/issues?q=label%3Afeature)

## Non-product stuff

* Develop UX brief, high-level plan
* Create blog
* Triage UI bugs on Bugzilla
* [BMO user survey](https://github.com/bugzilla/bugzilla-ux/wiki/BMO-user-survey)
* Reboot [bugzilla.org](https://www.bugzilla.org/)
