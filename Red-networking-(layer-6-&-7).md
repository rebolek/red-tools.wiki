This document describes the state of network protocols I wrote for Red.

## HTTP

Probably the most important protocol. All my HTTP-related work is in the [CASTR repo](https://gitlab.com/rebolek/castr/).

### Client

The client (basically `read` function) works. It’s possible to make a connection and read data from a server. 
Here’s a list of features:

* Support for different encodings than UTF-8. Currently, there is support for the 10 most popular non-CJK encodings. More can be added easily.

* Conversion to a proper Red type based on MIME headers.

* Support for different encodings (chunked, gzip, ...)

* Basic cookies support (cookies aren’t currently shared between sessions).

#### Missing features

##### DNS

It’s possible to write DNS resolver in Red but IMO it’s not worth it. Just use OS functions.

##### Redirection

Due to a bug in the new IO, redirection doesn’t work yet. The connection gets stalled when redirecting.

##### Caching

I’m not a big fan of `-thru` functions. They probably made sense 20 years ago but now HTTP defines a caching mechanism in a great detail and we should follow the specs. It’s not implemented yet because it’s been a low priority.

### Server

Red should have an HTTP server built in. It doesn’t need to be a full-fledged server, but it’s necessary to have at least a basic one for some workflows (OAuth2 authentication, etc.)

My [Hub server](https://gitlab.com/rebolek/castr/-/blob/master/hub.red) is probably an overkill for such a simple function (it focuses on security which is not so important for a basic web server that would run locally for a limited time) but it’s a good place to test the functionality. There is currently a bug in Red that prevents the server from running for a long time - probably some GC-related memory corruption.

## MQTT

[Red’s MQQT](https://github.com/rebolek/mqtt)

### Client and Server

Both client and server are developed together. The basic functionality is there, the client can connect to a server, the server can accept clients. It’s possible to subscribe to a feed (on both sides) and get messages. More advanced features aren’t implemented yet.

NOTE: Server is called `broker` in MQTT’s terminology.

## Redis

### Client

Red’s Redis client is a port of my Rebol3 Redis client. It implements full [RESP](https://redis.io/topics/protocol) specification. Improvements can be done with pipelining and PUB/SUB commands. However, that’s a low priority.

### Server

I have no intention to make Redis server in Red.

## MySQL

### Client

The client is able to connect to the server. Most commands are not implemented yet.

### Server

I have no intention to make MySQL server in Red.

## PostgreSQL

### Client

PostgreSQL client will be done once MySQL client is finished.

### Server

I have no intention to make MySQL server in Red.

## Websocket

### Client

### Server