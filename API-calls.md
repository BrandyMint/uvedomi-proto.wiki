```graphql
# POST /devices/:device/?token=123
# DELETE /devices/:device/?token=123

channels(query: "kiiiosk") {
  id,
  title,
  private
}
# GET /:device/channels
# GET /:device/channels/autocomplete?query=kiiiosk

subscribed_channels(udid: 123456, access_token: 123456) {
  id,
  title,
  private
}
# GET /:device/subscribed_channels/ios?udid=123456&access_token=123456
# 404 UDID/ANDROID_ID not found
# 401 Access token invalid

channel(id: 1, password: 123, udid: 123456) {
  id,
  title,
  private,
  messages {
    id,
    text,
    created_at
  }
}
# GET /:device/channels/:id?password=123&udid=123456
# 404 Channel not found
# 401 Password invalid
# 404 UDID/ANDROID_ID not found

create_subscription(channel_id: 1, password: 123, udid: 123456, access_token: 123) {
  subscriptions {
    channel_id
  }
}
# POST /:device/channels/:id/subscribe?password=123&udid=123456
# 404 Channel not found
# 401 Password invalid
# 404 UDID/ANDROID_ID not found
# 401 Access token invalid

delete_subscription(channel_id: 1, udid: 123456, access_token: 123) {
  subscriptions {
    channel_id
  }
}
# DELETE /:device/channels/:id/unsubscribe?udid=123456
# 404 Channel not found
# 404 UDID/ANDROID_ID not found
# 401 Access token invalid
```