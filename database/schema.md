# Sticker Tracker Database Schema

## Users

- id
- username
- email
- premium
- st_points
- created_at

## Collections

- id
- name
- type
- official

## Stickers

- id
- code
- name
- collection_id
- category

## UserStickers

- user_id
- sticker_id
- quantity

## Trades

- id
- user_id
- offering_sticker_id
- wanted_sticker_id
- status

## ScanHistory

- id
- user_id
- sticker_code
- scanned_at
