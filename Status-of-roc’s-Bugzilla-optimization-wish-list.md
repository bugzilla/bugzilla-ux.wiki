In 2013, Robert O’Callahan (roc) wrote a blog post titled [Optimizing Bugzilla Usage](https://robert.ocallahan.org/2013/01/optimizing-bugzilla-usage.html) that shared the same modern web application ideas with [BzDeck](https://github.com/bzdeck/bzdeck/wiki). These enhancements should all be included in Bugzilla, and this page aims to track the progress.

## Tracks which bugs have been modified since I last viewed them 

You can already choose “Updated Since Last Visit” from the query list on [My Dashboard](https://bugzilla.mozilla.org/page.cgi?id=mydashboard.html), which is useful but unnoticeable.

Using the [same API](https://bmo.readthedocs.io/en/latest/api/core/v1/bug-user-last-visit.html), we also have added a [new changes indicator](https://bugzilla.mozilla.org/show_bug.cgi?id=1469023) ([screenshot](https://twitter.com/BugzillaUX/status/1012407513826783233)) to bugs, just like Slack. Upcoming enhancements include: [logging the last visit timestamp on all visited bugs even if the user is not involved](https://bugzilla.mozilla.org/show_bug.cgi?id=1481106) and [highlighting bugs with new changes on bug lists](https://bugzilla.mozilla.org/show_bug.cgi?id=1472450) as seen on GitHub issues.

We also need an [All Unreads view like Slack](https://slackhq.com/a-new-way-to-catch-up-in-slack).

## Preloads the complete data for those bugs 

No progress. This can be done once Bugzilla becomes a (mostly) single-page app.

## Lets me instantly move from one bug to the next 

Bugzilla offers a bug list navigation that will soon be [reimplemented](https://bugzilla.mozilla.org/show_bug.cgi?id=1496879) to fix a dozen of bugs and introduce keyboard shortcuts allowing to move around just by hitting `[` or `]`.

Still, you need a page navigation to move between bugs or go back to a bug list. To solve the inefficiency, our goal is naturally introducing a 2 or 3-pane UI that can be seen on BzDeck, [Jira](https://confluence.atlassian.com/jirasoftware/jira-software-7-10-x-release-notes-949226697.html), [Skype](https://blogs.skype.com/news/2019/03/07/the-new-skype-for-web-is-here/), [Facebook Messenger](https://techcrunch.com/2015/04/08/facebook-messenger-desktop/) and [various modern email clients](https://www.monterail.com/blog/2016/the-power-of-email-clients-why-did-we-redesign-thunderbird). It will merge My Dashboard and replace the [useless homepage](https://bugzilla.mozilla.org/show_bug.cgi?id=130835).

## When displaying an updated bug, scrolls automatically to the first update that I haven’t already seen 

Following the success of the [fixed, compact global header](https://bugzilla.mozilla.org/show_bug.cgi?id=1376826) ([screenshot](https://twitter.com/BugzillaUX/status/943694235819061248)), we’ll soon [make the bug header fixed](https://bugzilla.mozilla.org/show_bug.cgi?id=1330451), and finally [implement the auto scroll](https://bugzilla.mozilla.org/show_bug.cgi?id=1534087).

## Lets me make changes in situ 

So far, we only have the Follow button that allows you to add themselves to the bug’s CC list. We need to solve the mid-air collision issue (see below) before [making bug pages Ajaxy](https://bugzilla.mozilla.org/show_bug.cgi?id=325501) by replacing a traditional form submission with [background API calls](https://bmo.readthedocs.io/en/latest/api/core/v1/bug.html#update-bug).

## When committing changes, instantly move to the next bug 

The bug list navigation already allows to do this. Go to the [User Preferences](https://bugzilla.mozilla.org/userprefs.cgi?tab=settings) page and change the “After changing a bug” option, which has to be more discoverable.

## If there’s a mid-air collision, alert me even if I happen to be looking at some other bug at the time 

We should be completely ditching mid-air collisions. See below for the plan.

## Try to avoid mid-air collisions by receiving notifications of updates by other users while I’m viewing the bug 

Bugzilla once had a [WebSockets](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)-based push notification system called [Bugzfeed](https://wiki.mozilla.org/BMO/ChangeNotificationSystem), and [BzDeck was using it](https://github.com/bzdeck/bzdeck/issues/42) for real-time timeline updates. Bugzfeed was later [decommissioned](https://bugzilla.mozilla.org/show_bug.cgi?id=1365450) due to the lack of usage and architectural complexity.

The good news is, Bugzilla has then introduced an application framework called Mojolicious that comes with [real-time web features](https://mojolicious.org/perldoc/Mojolicious/Guides/Cookbook#REAL-TIME-WEB) including the native support for [EventSource](https://developer.mozilla.org/en-US/docs/Web/API/EventSource) and WebSockets. We hope Bugzfeed can be [reimplemented with Mojolicious](https://bugzilla.mozilla.org/show_bug.cgi?id=1281087) relatively easily, and real-time updates can be implemented on it.

Mojolicious currently lacks the modern [Push API](https://developer.mozilla.org/en-US/docs/Web/API/Push_API) support. Once included, we can offer push notifications on desktop and mobile even when Bugzilla is not opened in a browser tab.
