```graphql
get_channels() {
  id,
  title,
  private
}
# GET /channels

get_subscribed_channels(uuid) {
  id,
  title,
  private
}
# GET /subscribed_channels?uuid=123456

autocomplete(query) {
  channels {
    id,
    title,
    private
  }
}
# GET /channels/autocomplete?query=kiiiosk

get_channel(id, password, uuid) {
  id,
  title,
  private,
  messages {
    id,
    text
  }
}
# GET /channels/:id?password=123&uuid=123456

create_subscription(id, password, uuid) {
  subscriptions {
    id
  }
}
# POST /channels/:id/subscribe?password=123&uuid=123456

delete_subscription(id, uuid) {
  subscriptions {
    id
  }
}
# DELETE /channels/:id/unsubscribe?uuid=123456
```