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

autocomplete_channels(query: "kiiiosk") {
  id,
  title,
  private
}
# GET /channels/autocomplete?query=kiiiosk

channel(id: 1, password: 123, uuid: 123456) {
  id,
  title,
  private,
  messages {
    id,
    text
  }
}
# GET /channels/:id?password=123&uuid=123456

create_subscription(id: 1, password: 123, uuid: 123456) {
  subscriptions {
    id
  }
}
# POST /channels/:id/subscribe?password=123&uuid=123456

delete_subscription(id: 1, uuid: 123456) {
  subscriptions {
    id
  }
}
# DELETE /channels/:id/unsubscribe?uuid=123456
```