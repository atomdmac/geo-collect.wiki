# Geo-Collect API Definition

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
### Client - Server
- server:get:players
- server:get:players:[idPlayer]
- server:set:players:[idPlayer]
  - idPlayer
  - labelPlayer
  - latitude
  - longitude