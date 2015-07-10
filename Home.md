Welcome to the lua-resty-api-metrics wiki!

```
So, the only catch here is that you have to import the forked redis driver:
https://github.com/fanhattan/lua-resty-redis

My lua_package_path looks like this:

lua_package_path "/Users/travisbell/workspace/lua-resty-redis/lib/?.lua;;/Users/travisbell/workspace/lua-resty-rate-limit/lib/?.lua;/Users/travisbell/workspace/lua-resty-api-metrics/lib/?.lua;";
```


https://gist.github.com/travisbell/bd328ab8d12f8b824f17