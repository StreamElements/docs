---
title: Widget Storage
description: "Listen for configuration and data changes on a widget instance."
wsTopic: 'channel.widget.storage'
scope: 'overlays:read'
---

Use the channel ID as the room. One channel can run several copies of a widget. Match `data.widgetInstanceId` to your instance before applying a change.

| `data.type` | What changed |
| --- | --- |
| `data.config.update.json` | A published configuration version. Read it from `data.value`. |
| `data.managed.update` | Managed data changed. Fetch the current data for the instance. |
| `data.persistent.update.key` | A persistent key changed. Read `data.key`, `data.value` and `data.requestKey`. Some updates include `data.uniqueKey`. |

## Example

```json
{
  "type": "message",
  "id": "01J6VTDB25SX14GDBDFZWDX3M9",
  "ts": "2026-12-19T13:00:00Z",
  "topic": "channel.widget.storage",
  "room": "577c0455f9a31ea72a36b2b3",
  "data": {
    "type": "data.persistent.update.key",
    "widgetInstanceId": "8bf7bdf5-8e7c-4c80-a67a-05af0693c680",
    "key": "score",
    "value": "42",
    "requestKey": "score-update-42"
  }
}
```

For messages that widgets send, see [Widget Events](/websockets/topics/channel-widget-events).
