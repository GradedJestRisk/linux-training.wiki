# Network

## Overview


List:

-   get list of opened ports `sudo lsof -i -P -n | grep LISTEN`
-   kill process listening on specific port
    `lsof -ti tcp:``<PORT>`{=html}` | xargs kill`
-   get active internet interface
-   monitor traffic `sudo itop` or `sudo itop -i ``<INTERFACE>`{=html}
-   export port through ngrok: `./ngrok http 80`
-   get domain details `whois ``<DOMAIN>`{=html}
-   get DNS details `host -v ``<DOMAIN>`{=html}

## make HTTP requests

### wget

Download file, ignoring networks problems
```shell
wget --retry-connrefused --waitretry=1 --read-timeout=20 --timeout=15 --tries=0  $URL
```


### curl

#### Make many request 

Send request each second and show result (you can switch to 100 ms
interval using `0.1`

`watch -n 1 curl `[`http://httpbin.org/get`](http://httpbin.org/get)

#### Save output 

`curl --request GET `[`http://httpbin.org/get`](http://httpbin.org/get)` > response.json`

`response.json`

    {
      "args": {}, 
      "headers": {
        "Accept": "*/*", 
        "Host": "httpbin.org", 
        "User-Agent": "curl/7.68.0", 
        "X-Amzn-Trace-Id": "Root=1-5fabfe89-5d7010b37c48e02f34fe140d"
      }, 
      "origin": "81.254.35.63", 
      "url": "http://httpbin.org/get"
    }

#### Send data in payload 

##### Literal

Example in JSON

    curl --header "Content-Type: application/json" \
      --request PUT \
      --data '{"username":"xyz","password":"xyz"}' \
      http://httpbin.org/put

##### From file 

Use `--data-binary`, using `@` metacharacter to specify file location

    curl --header "Content-Type: text/xml" \
      --request PUT \
      --data-binary "@path/to/file" \
      http://httpbin.org/put

##### Summary

To send:

-   with URL encoding: `--data-urlencode`
-   a form `application/x-www-form-urlencoded`:
    -   file allowed : `--data` or `--data-ascii`
    -   file not allowed: `--data-raw`
-   with no processing (file allowed): `--data-binary`

#### Store return value in variable

An example to provide token in request

Get token

    TOKEN=$(curl  \
      --request POST  \
      --data "grant_type=password&username=sco.admin%40example.net&password=pix123&scope=pix-orga" \
      http://localhost:3000/api/token |  jq --raw-output .access_token) 

Make request using token (not working, why ?)

    curl --header "Authorization: Bearer $(TOKEN)" http://localhost:3000/api/users/me

#### Read headers in file 

An example to store token

Get and store token

     curl  \                                                                          
      --request POST  \
      --data "grant_type=password&username=sco.admin%40example.net&password=pix123&scope=pix-orga" \
      http://localhost:3000/api/token |  jq --raw-output .access_token > token.txt

Build headers file

    echo -e "Authorization: Bearer $(cat token.txt)" > headers.txt

Make request using token

    curl --header "@./headers.txt" http://localhost:3000/api/users/me | jq .

#### Send form data

List response: - HTTP code `-w "%{http_code}"` - headers `-D -`

Send form data from file and get token from response header

    curl \
    'http://localhost:3000/api/saml/assert' \
    -H 'Content-Type: application/x-www-form-urlencoded'\ 
    --data "@./form-data.txt" \
    -w "%{http_code}" \ 
    -D -

### httpie
https://httpie.io/cli

Send JSON with headers
```shell
http PUT pie.dev/put X-API-Token:123 name=John
```

Download
```shell
http pie.dev/image/png > image.png
```


## sniff local calls to outside 

Install httpry
```shell
sudo apt-get install -y httpry
```

First, get interface name `route`

In another terminal, get this ready
```shell
    curl --header "Content-Type: application/json" \                                          
      --request PUT \
      --data '{}' \
      http://httpbin.org/put
```


Then:

-   overview : `sudo httpry -i INTERFACE_NAME`

You will get
```shell

```
    Starting capture on enp0s31f6 interface
    2020-05-14 21:31:36 192.168.1.14    34.230.193.231  >   PUT httpbin.org /put    HTTP/1.1    
    2020-05-14 21:31:36 34.230.193.231  192.168.1.14    <   -   -   -   HTTP/1.1    100 

-   details: `sudo tcpflow -p -c -i INTERFACE_NAME port 80`

You wil get
```shell

```
    192.168.001.014.45326-034.230.193.231.00080: PUT /put HTTP/1.1
    Host: httpbin.org
    User-Agent: curl/7.58.0
    Accept: */*
    Content-Type: application/json
    Content-Length: 35
    {"username":"xyz","password":"xyz"}
    (..)
