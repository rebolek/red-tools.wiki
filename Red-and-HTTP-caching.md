# Red caching is wrong.

`-thru` functions are relicts of a bygone era. The sooner we get rid of them the less damage they can make. And I believe that switch from SimpleIO to FullIO is the right moment to do the switch.

 ## Why

1) it ignores HTTP caching rules. This is the basis for all other problems.

2) it caches errors - if the server responds for example with 504 timeout, it gets cached and is returned always even if the server works fine.

3) Cache is never invalidated and must be reloaded using `update`.

4) Having `read` and `read-thru` makes no sense. Caching is part of HTTP and should be handled accordingly /this is basically a repeat of #1, but this point is really important).

5) Cache structure is suboptimal. Storing hash instead of filename makes sense because of file system incompatibilities but at least one directory per server would make sense for better cache handling.

## So, what should be done?

1) Caching should be transparent. `read-thru` should be used only for forced caching (see below).

2) Use HTTP headers. All info is there.

3) Sometimes it's useful to cache even if the headers say you shouldn't. Let that be `read-thru`'s job.

4) `path-thru` is fine, you're cool.

5) As it's useful to force caching it's also useful to disable caching at all, which leads me to

6) There should be cache-related settings in `system` object. 

## How should the cache look like?

* The current structure should add one level - a separate directory per SLD (e.g. example.org). Caching files by hash makes sense even if MD5 could be replaced by something useful like SHA1 at least.

* Keeping validity date is necessary. However, having DB for all cached files is overkill. Oldes proposed this should be dealt with on a filesystem level, which is one possibility, I prefer having an index of files with expiration dates in each server's (or even `XX` structure) directory. While it adds some work on the Red side, it lowers dependency on a filesystem. Such index would be a simpe key/value pair of filename/hash and expiration date.

## Resources

https://httptoolkit.tech/blog/http-wtf/