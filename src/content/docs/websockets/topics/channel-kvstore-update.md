---
title: Key-value Store Updates
description: "Receive changes to keys in a channel's key-value store."
wsTopic: 'channel.kvstore.update'
scope: 'kvstore:read'
---

Use the channel ID as the room. Each change includes the key and its new JSON value. Filter on `data.key` before updating your widget. After reconnecting, read the current value again to pick up changes you may have missed.

## Example

```json
{
  "type": "message",
  "id": "01J6VTDB25SX14GDBDFZWDX3M9",
  "ts": "2026-12-19T13:00:00Z",
  "topic": "channel.kvstore.update",
  "room": "577c0455f9a31ea72a36b2b3",
  "data": { "key": "customWidget.score", "value": 42 }
}
```
