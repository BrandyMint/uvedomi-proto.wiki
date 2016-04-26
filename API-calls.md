```
get_channels(subscribed) {
  id,
  title,
  private,
  unread_messages_count
}
GET /channels?subscribed=true

get_channel(id) {
  id,
  title,
  private,
  messages {
    id,
    text
  }
}
GET /channels/:id

create_subscription(id, password) {
  ids
}
POST /channels/:id/subscribe
```