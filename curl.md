# curl

## Failure

`curl` tries any query just one time, but you can ask him to keep trying.

Parameters:
- `retry`: how much "times" he should try
- `retry-delay` : rest time between tries
- `retry-max-time` : ceiling time

https://everything.curl.dev/usingcurl/downloads/retry.html

>  most operations in curl have no time-out by default

Parameters:
- `connect-timeout` : to connect
- `max-time` : to complete (will fail even if query is going on successfully)

https://everything.curl.dev/usingcurl/timeouts.html