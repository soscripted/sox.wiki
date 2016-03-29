###Contributing to SOX

Thank you for considering to contribute to SOX! :)

Please follow these steps when adding a new feature:

1. Write a function that implements the new feature you're adding. Give it a simple, unique name in `CamelCase`
2. Add it to the bottom of [`sox.features.js`](https://github.com/soscripted/sox/blob/master/sox.features.js)
3. Add it to the appropiate category in the JSON file [`sox.features.info.json`](https://github.com/soscripted/sox/blob/master/sox.features.info.json). Each feature must have a `desc` -- a short description that will be displayed in the control panel. Make sure you give it the same name as your CamelCase function name. You can also add `enableOnSites` or `disableOnSites` to make the feature run on selected sites. A comma-separated string with API site names is required.
4. If you have any extra CSS that you need for your feature, add it at the bottom of [`sox.css`](https://github.com/soscripted/sox/blob/master/sox.css)
5. Submit a pull request to the **dev** branch. The changes will be checked and should be pushed if all is well :-)

Some rules...

- A short description of the function (the same you add to `sox.user.js`) should be added on the first line of the function, in the form of: `// Description: [description here]`
- All functions should run within their defined areas, eg. not running unless they need to
- CSS rule definitions should be prepended with the name of the function for which they are defined. eg `.functionName-element`

We have a chat room at Stack Apps, where you can request access to and ask for help/questions/tell us about something. Access it at http://chat.stackexchange.com/rooms/35418/ :)

###Helper Functions

SOX has a few helper functions added to it to make it easy to determine common things. You can see these at https://github.com/soscripted/sox/blob/master/sox.helpers.js.

Note: `*` means the function returns `false` if the user is not logged in.

- `SOHelper.getUserId()`*: returns the logged in user's ID on the current site
- `SOHelper.getUsername()`*: returns the logged in user's display name
- `SOHelper.getReputation()`*: returns the logged in user's reputation
- `SOHelper.getSiteURL(type)`: if `type` is `full`, the URL with the `http://` is returned, else it is simply the hostname (eg. `stackoverflow.com`)
- `SOHelper.getSiteName()`: returns the site name (eg. `Meta Stack Exchange` or `Stack Overflow`)
- `SOHelper.getAPISiteName()`: returns the API sitename (eg. `meta` or `stackoverflow`)
- `SOHelper.getQuestionId()`: returns the current question's ID
- `SOHelper.isLoggedIn()`*: returns `true` if the user is logged in
- `SOHelper.getSiteIcon()`: returns the icon class name for the current site (eg. `favicon-stackoverflow`)
- `SOHelper.getMetaSiteIcon()`: returns the icon class name for the current site's meta (eg. `favicon-stackoverflowmeta`)
- `SOHelper.isOnUserProfile()`: returns `true` if the user is on the profile page, else it returns `false`
- `SOHelper.getFromAPI(type, id, sitename, callback, sortby)`: a very basic way to get info from the API. Parameters:
    - `type`: a method listed on https://api.stackexchange.com/docs
    - `id`: the ID for the thing you want info on (eg. comment/answer/question id)
    - `sitename`: the site's API name (get that from getAPISiteName())
    - `callback`: the callback with data
    - `sortby`: something to sort by
- `SOHelper.isBeta()`: returns `true` if the site is in beta, else `false`
- `SOHelper.getSiteType()`: returns `chat`, or `meta` depending on whether the user is on chat, or meta 
- `SOHelper.hasPriv(priv)`*: please see the [source](https://github.com/soscripted/sox/blob/master/sox.helpers.js#L43) to see what the `priv` parameter may be. This function returns `true` if the logged in user has the reputation points required to have a certain `priv`, else it returns `false`.