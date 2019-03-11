Coming (hopefully) 2019. Triage needed.

## Site-wide enhancements

* Refine UI design with new custom icons
* Basic mobile support
* [Create hovercards for user, bug, product, component](https://bugzilla.mozilla.org/show_bug.cgi?id=1146763)

## Bug detail page

* UX analysis
* Real time updates (avoid mid-air collisions)
    * [Bugzfeed](https://mrcote.info/blog/2014/04/04/bugzfeed-bugzilla-push-notifications/) was based on WebSockets which doesn’t work with HTTP/2
    * [Web Push](https://developer.mozilla.org/en-US/docs/Web/API/Push_API) is not supported in [Mojolicious](https://bugzilla.mozilla.org/show_bug.cgi?id=1455495) yet, but [server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events) can be used instead
* Ajaxify comment posting 
* Bug tags replacing keywords
* [Show bug references inline (auto linking whenever a comment is posted) like GitHub issues](https://bugzilla.mozilla.org/show_bug.cgi?id=12926)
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
    * Make Component Watching more noticeable so they won’t miss any change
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
