This document describes the state of network protocols I wrote for Red.

## HTTP

Probably the most important protocol.

### Client

The client (basically `read` function) works. It’s possible to make a connection and read data from a server. There are some missing features:

1) 

### Server

## MQTT

[Red’s MQQT](https://github.com/rebolek/mqtt)

Both client and server are developed together. The basic functionality is there, the client can connect to a server, the server can accept clients. It’s possible to subscribe to a feed (on both sides) and get messages.

### Client

### Server

(Called `broker` in MQTT’s terminology).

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