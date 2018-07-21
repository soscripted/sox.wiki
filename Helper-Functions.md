# SOX Helper Functions

Below is a list of all the helper functions SOX provides. We encourage you to use them to perform common tasks!

- `sox.debug(message, [message2, message3, ...])`: does `console.debug` to the console, prepended with `SOX: `. Only logs if user has enabled debugging
- `sox.log(message, [message2, message3, ...])`: does `console.log`, prepended with `SOX: `
- `sox.warn(message, [message2, message3, ...])`: does `console.warn`, prepended with `SOX: `
- `sox.error(message, [message2, message3, ...])`: does `console.error`, prepended with `SOX: `
- `sox.loginfo(message, [message2, message3, ...])`: does `console.info`, prepended with `SOX: `

---

- `sox.settings.accessToken`: returns the user's access token; you **shouldn't** need to use this, becaues the `sox.helpers.getFromAPI()` function (below) should allow you to use the API with the access token itself

---

- `sox.helpers.getFromAPI(type, id, sitename, filter, callback, sortby)`: sends a AJAX GET request to the API with the type `type` and id(s) `id` (comma seperated if more than one) on site `sitename`, passing the data back to `callback`. `sortby` is optional.
- `sox.helpers.observe(elements, callback, toObserve)`: sets up a MutationObserver to call `callback` (passing the mutated elements) if any element in the jQuery `elements` object is mutated. `toObserve` is optional and can be used to specify which part of the page to watch for mutations in.
- `sox.helpers.getIDFromAnchor(anchor)`: returns the ID from a Stack Exchange link, or `null` if not found.
- `sox.helpers.getSiteNameFromAnchor(anchor)`: returns the sitename from a Stack Exchange link, or `null` if not found.
- `sox.helpers.

---

- `sox.site.id`: get the current site ID
- `sox.site.name`: get the current site's name
- `sox.site.type`: get the current site's type (`beta`/`main`/`meta`/`chat`)
- `sox.site.url`: get the current page's hostname (e.g. `meta.stackexchange.com`)
- `sox.site.href`: get the current page's URL (e.g. `https://meta.stackexchange.com/questions/blah/blah`)

---

- `sox.location.on(location)`: returns `true` if the current page's URL matches a given `location` string (internally uses `indexOf`)
- `sox.location.onUserProfile`: returns `true` if the user is currently on a user profile
- `sox.location.onQuestion`: returns `true` if the user is currently on a question page
- `sox.location.match(matchPattern)`: returns true if the current page matches a given [`matchPattern'](https://developer.chrome.com/extensions/match_patterns). `SE1.0` is a special pattern which checks for whether the current site is either Area51 or the main Stack Exchange site.

---

- `sox.user.id`: returns the current user's ID
- `sox.user.rep`: returns the current' user's reputation level
- `sox.user.name`: returns the current user's username
- `sox.user.loggedIn`: returns `true` if the user is logged in
- `sox.user.hasPrivilege(privilege)`: returns `true` if the current user has enough reputation to have a certain `privilege` (this is a string, and is the privilege name you see on the main privileges page)