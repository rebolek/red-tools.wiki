This document describes the state of network protocols I wrote for Red.

# List of Red’s protocols

## HTTP

Probably the most important protocol. All my HTTP-related work is in the [CASTR repo](https://gitlab.com/rebolek/castr/).

### Client

The client (basically `read` function) works. It’s possible to make a connection and read data from a server. 
Here’s a list of features:

* Support for different encodings than UTF-8. Currently, there is support for the 10 most popular non-CJK encodings. More can be added easily.

* Conversion of response to a proper Red type based on MIME headers.

* Conversion of Red request data to HTTP form (both GET and POST request).

* Support for different encodings (chunked, gzip, ...)

* Basic cookies support (cookies aren’t currently shared between sessions).

#### Missing features

##### DNS

It’s possible to write DNS resolver in Red but IMO it’s not worth it. Just use OS functions.

##### Redirection

Due to a bug in the new IO, redirection doesn’t work yet. The connection gets stalled when redirecting.

##### Caching

I’m not a big fan of `-thru` functions. They probably made sense 20 years ago but now HTTP defines a caching mechanism in great detail and we should follow the specs. It’s not implemented yet because it’s been a low priority.

### Server

Red should have an HTTP server built-in. It doesn’t need to be a full-fledged server, but it’s necessary to have at least a basic one for some workflows (OAuth2 authentication, etc.)

My [Hub server](https://gitlab.com/rebolek/castr/-/blob/master/hub.red) is probably overkill for such a simple function (it focuses on security which is not so important for a basic web server that would run locally for a limited time) but it’s a good place to test the functionality. There is currently a bug in Red that prevents the server from running for a long time - probably some GC-related memory corruption.

You can see the server in action [here](https://rblk.eu/).

## MQTT

* [MQTT spec](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html)
* [MQTT client](https://github.com/rebolek/mqtt)

### Client and Server

Both client and server are developed together. The basic functionality is there, the client can connect to a server, the server can accept clients. It’s possible to subscribe to a feed (on both sides) and get messages. More advanced features aren’t implemented yet.

NOTE: Server is called `broker` in MQTT’s terminology.

## Redis

* [Redis spec](https://redis.io/topics/protocol)
* [Redis client](https://gitlab.com/rebolek/protocols/-/tree/main/redis)

### Client

Red’s Redis client is a port of my Rebol3 Redis client. It implements full [RESP](https://redis.io/topics/protocol) specification. Improvements can be done with pipelining and PUB/SUB commands. However, that’s a low priority.

### Server

I have no intention to make Redis server in Red.

## MySQL

* [MySQL spec](https://dev.mysql.com/doc/dev/mysql-server/latest/PAGE_PROTOCOL.html)
* [MySQL client](https://gitlab.com/rebolek/protocols/-/blob/main/mysql/mysql-client.red)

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

* [Websocket - RFC 6455](https://datatracker.ietf.org/doc/html/rfc6455)
* [Websocket client and server](https://gitlab.com/rebolek/protocols/-/tree/main/websocket)

### Client and Server

Both client and server are in the early stage and don’t work properly yet.

# Comparison to Rebol

Here’s a list of Rebol’s protocols (version 2.7.8, 6-1-2011) and notes about the state of support in Red:

## Finger 

* [Finger - RFC 1288](https://datatracker.ietf.org/doc/html/rfc1288)

Finger is an easy protocol and it makes sense to support it.

## Whois 

* [Whois - RFC 3912](https://datatracker.ietf.org/doc/html/rfc3912)

Whois is a very simple protocol that can be implemented in a few lines. It makes sense to support it.

## Daytime 

* [Daytime - RFC 867](https://datatracker.ietf.org/doc/html/rfc867)
* [Time - RFC 867](https://datatracker.ietf.org/doc/html/rfc867)
* [NTP - RFC 5905](https://datatracker.ietf.org/doc/html/rfc5905)

While both Daytime and Time protocol are very easy to implement, if we want to support time synchronization in Red, we should focus on NTP instead.

## Email: SMTP ESMTP POP IMAP 

* [ESMTP - RFC 1869](https://datatracker.ietf.org/doc/html/rfc1869)
* [SMTP-AUTH - RFC 2554](https://datatracker.ietf.org/doc/html/rfc2554)
* [IMAP - RFC 9051](https://datatracker.ietf.org/doc/html/rfc9051)

Adding support for SMTP and IMAP (over SSL) makes sense.

## HTTP 

See above.

## FTP 

FTP is considered insecure and is being abandoned. Other protocols are recommended instead. IMO it makes no sense to support FTP directly.

## NNTP

I doubt that NNTP is still being used widely in 2021. It’s probably not worth implementing.