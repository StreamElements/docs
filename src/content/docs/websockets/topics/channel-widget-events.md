---
title: Widget Events
description: "Receive messages from widgets on a channel."
wsTopic: 'channel.widget.events'
scope: 'overlays:read'
---

Subscribe in the channel's room. Check `data.widgetInstanceId` before handling the message. The widget defines the contents of `data.data`. The `origin` object identifies the sender, and `outOfBand` passes through the sender's delivery flag.

## Example

```json
{
  "type": "message",
  "id": "01J6VTDB25SX14GDBDFZWDX3M9",
  "ts": "2026-12-19T13:00:00Z",
  "topic": "channel.widget.events",
  "room": "577c0455f9a31ea72a36b2b3",
  "data": {
    "type": "message.event",
    "widgetInstanceId": "8bf7bdf5-8e7c-4c80-a67a-05af0693c680",
    "outOfBand": false,
    "data": { "score": 42 },
    "origin": {
      "type": "widget",
      "widgetInstanceId": "8bf7bdf5-8e7c-4c80-a67a-05af0693c680"
    }
  }
}
```

Listen for saved configuration and data changes on [Widget Storage](/websockets/topics/channel-widget-storage).
