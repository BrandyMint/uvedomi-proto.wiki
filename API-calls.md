```graphql
channels() {
  id,
  title,
  private
}
# GET /channels

subscribed_channels(uuid: 123456) {
  id,
  title,
  private
}
# GET /subscribed_channels?uuid=123456
# 404 UUID not found

autocomplete_channels(query: "kiiiosk", uuid: 123456) {
  id,
  title,
  private
}
# GET /channels/autocomplete?query=kiiiosk
# 404 UUID not found

channel(id: 1, password: 123, uuid: 123456) {
  id,
  title,
  private,
  messages {
    id,
    text,
    created_at
  }
}
# GET /channels/:id?password=123&uuid=123456
# 401 Password invalid
# 404 Channel not found
# 404 UUID not found

create_subscription(channel_id: 1, password: 123, uuid: 123456) {
  subscriptions {
    channel_id
  }
}
# POST /channels/:id/subscribe?password=123&uuid=123456
# 401 Password invalid
# 404 Channel not found
# 404 UUID not found

delete_subscription(channel_id: 1, uuid: 123456) {
  subscriptions {
    channel_id
  }
}
# DELETE /channels/:id/unsubscribe?uuid=123456
# 404 UUID not found
```