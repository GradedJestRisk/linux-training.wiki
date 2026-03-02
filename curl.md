# curl

## Setup

2 ways:
- curl configuration file `~/.curlrc` for each call;
- environment variable for a single call.


### Proxy

You can disable proxy with `--noproxy`
```shell
curl --noproxy '*' http://www.stackoverflow.com
```

`.curlrc`
```text
proxy = 1.2.3.4
noproxy = .dev,localhost,127.0.0.1
```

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

## write 

### write-out

Output response code and time elapsed
```
--write-out "%{http_code} - %{time_total}\n"
```

[variables](https://curl.se/docs/manpage.html#-w)