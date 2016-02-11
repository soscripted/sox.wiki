###Welcome to the SOX Contributing Wiki!

It's really easy to contribute to SOX -- just follow some simple steps:

1. Write a function that implements the new feature you're adding. Give it a simple, unique name in CamelCase
2. Add it to the bottom of [`sox.features.js`](https://github.com/soscripted/sox/blob/master/sox.features.js)
3. If you have any extra CSS that you need, add it at the bottom of [`sox.css`](https://github.com/soscripted/sox/blob/master/sox.css)
4. Add the function ID to [`sox.user.js`](https://github.com/soscripted/sox/blob/master/sox.user.js), in the correct category at the bottom of the file. Make sure you add a description.
5. Submit a pull request. The changes will be checked and should be pushed in the next dev or main version.

Some rules...

- A short description of the function (the same you add to `sox.user.js`) should be added on the first line of the function, in the form of: `// Description: [description here]`
- All functions should run within their defined areas, eg. not running unless they need to
- CSS rule definitions should be prepended with the name of the function for which they are defined. eg `.functionName-element`