# Cache

## Purpose

In computer science in general, a cache is a mechanism that enables the system / software / hardware to avoid a costier mechanism. For instance, registries in processors are a kind of cache, since they enable the processor to avoid fetching information in the central memory.

In web browsers, the cache system enables the browser to avoid fetching a file from a server by storing it instead on the local hard drive. The use of a database is recommended as the cache manager needs to keep track of the files it downloaded by matching their url to the local file.

## Policies

Of course a web browser would not be of much use if it downloaded pages once, and then only let you access them from your local hard drive. Wether a file needs to be kept in the cache or not, for how long and so on... all of that are called **cache policies** and a web browser needs to implement those.

A file is considered either **fresh** or **stale** . A stale file should of course not be used and rather be removed from the cache.

TODO: I still have to determine what browsers do with stale files, if they run a garbage collector of some kind instead of simply waiting for the user to require the ressource again, wether they adapt the policies to the user's behavior and so on.

## Headers

Browsers do not just read the file directly. The Http protocol joins metadata (headers) to the data itself (body). The java class URLConnection allows you to read the headers of a given URL (setup by the server).

## Links

* https://pressidium.com/blog/2017/browser-cache-work/
