**From Bryan Smith - github/bryanrsmith**
* References to `window` will prevent it from being used in a service worker
* I opted not to include a hard dependency on a polyfill so that it could also be used in node with a polyfill like isomorphic-fetch
* IE and Edge don't properly set headers when using Blob bodies, and you may want to work around that. https://github.com/aurelia/fetch-client/blob/master/src/http-client.js#L180-L184

**From David Graham - github.com/dgraham**
* Function builder pattern similar to github.com/mjackson/http-client

**From Matthew Andrews - github.com/matthew-andrews**
* Suggest to /whatwg/fetch
