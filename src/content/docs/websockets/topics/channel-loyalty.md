---
title: Loyalty Store
description: "Track changes to loyalty store items and redemptions."
---

Use the channel ID as the room. Both topics require `store:read`. Load the current store before using these events to keep it up to date. Refresh it after reconnecting.

## Items

Subscribe to `channel.loyalty.items`. Use `data.action` to distinguish `create` and `update` and match `data.item._id` to your local item. The event carries a partial item. Keep any fields you already have when the update omits them.

```json
{
  "type": "message",
  "id": "01J6VTDB25SX14GDBDFZWDX3M9",
  "ts": "2026-12-19T13:00:00Z",
  "topic": "channel.loyalty.items",
  "room": "577c0455f9a31ea72a36b2b3",
  "data": {
    "action": "update",
    "item": {
      "_id": "507f1f77bcf86cd799439011",
      "name": "Choose the next map",
      "enabled": true,
      "cost": 500
    }
  }
}
```

## Redemptions

Subscribe to `channel.loyalty.redemptions`. The `data` object contains the redemption. Use `data._id` to identify the redemption and `data.item._id` to identify the item. Different redemptions of the same item have different IDs.

| Field | Meaning |
| --- | --- |
| `data.redeemer.username` | Name of the viewer who redeemed the item |
| `data.item.name` | Item name |
| `data.item.type` | Item type |
| `data.message` | Viewer message, when supplied |

A redemption can also generate a channel activity. If you subscribe to both streams, choose a single source for the live alert.
