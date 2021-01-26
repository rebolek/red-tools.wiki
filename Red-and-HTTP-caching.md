Red caching is wrong.

1) it ignores HTTP caching rules. This is the basis for all other problems.

2) it caches errors - if the server responds for example with 504 timeout, it gets cached and is returned.

3) Cache is never invalidated and must be reloaded using `update`

4) Having `read` and `read-thru` makes no sense. Caching is part of HTTP and should be handled accordingly.

5) Cache structure is suboptimal. Storing hash instead of filename makes sense because of file system incompatibilities but at least one directory per server would make sense for better cache handling.