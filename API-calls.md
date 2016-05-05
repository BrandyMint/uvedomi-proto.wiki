```graphql
channels(query: "kiiiosk") {
  id,
  title,
  private
}
# GET /channels
# GET /channels/autocomplete?query=kiiiosk

subscribed_channels(udid: 123456, token: 123) {
  id,
  title,
  private
}
# GET /subscribed_channels/:device/?udid=123456&token=123
# 400 No token
# 400 No UDID/ANDROID_ID

# channel(id: 1, password: 123, udid: 123456) {
#   id,
#   title,
#   private,
#   messages {
#     id,
#     text,
#     created_at
#   }
# }
# GET /channels/:device/:id?password=123&udid=123456
# 404 Channel not found
# 401 Password invalid
# 400 No UDID/ANDROID_ID

create_subscription(channel_id: 1, password: 123, token: 123, udid: 123456) {
  subscriptions {
    channel_id
  }
}
# POST /channels/:device/:id/?password=123&udid=123456
# 404 Channel not found
# 401 Password invalid
# 400 No token
# 400 No UDID/ANDROID_ID

delete_subscription(channel_id: 1, token: 123, udid: 123456) {
  subscriptions {
    channel_id
  }
}
# DELETE /channels/:device/:id/?udid=123456
# 404 Channel not found
# 400 No token
# 400 No UDID/ANDROID_ID
```