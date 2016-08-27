# Geo-Collect API Definition
This is the specification for how the client and server will communicate.  It is a work-in-progress and is likely to change drastically over the next month or so.

## World Map
### Client -> Server
- server:get:world:geohashes
- server:get:world:[idGeohash]
- server:get:world:[idGeohash]/items
- server:get:world:[idGeohash]/items/[idItem]

## Geohash
### Client -> Server
- server:get:geohash:[idGeohash]
- server:put:geohash:[idGeohash]
  - Any Geohash property

## Player
### Client -> Server
- server:get:players
- server:get:players:[idPlayer]
- server:set:players:[idPlayer]
  - idPlayer
  - labelPlayer
  - latitude
  - longitude