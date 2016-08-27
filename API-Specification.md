# Geo-Collect API Definition
This is the specification for how the client and server will communicate.  It is a work-in-progress and is likely to change drastically over the next month or so.

## Assumptions & Format
- Messages are sent between client and server as events using Socket.IO/websockets
- The format for event names is `[MessageTarget][Method][Game Entity Class][...]`
- Lists following an event definition specify parameters names and values that can be included as part of the event payload.  In cases where the method is "get", parameters are specified to request that the server include some information that it wouldn't include by default.  For example, when requesting initial information about a recently joined Geohash, the client may request that the server collate Item objects onto the returned Geohash JSON.

## Event Definitions

### World Map
- server:get:world:geohashes
- server:get:world:[idGeohash]
- server:get:world:[idGeohash]/items
- server:get:world:[idGeohash]/items/[idItem]

### Geohash
- server:get:geohash:[idGeohash]
- server:put:geohash:[idGeohash]
  - Any Geohash property

### Player
- server:get:players
- server:get:players:[idPlayer]
- server:set:players:[idPlayer]
  - idPlayer
  - labelPlayer
  - latitude
  - longitude