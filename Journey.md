## Useful curl commands
#### How to use curl to get your ActivityPub inbox

    curl -X GET 'http://localhost:8081/actor/inbox' -H "Accept: application/activity+json; profile=\"https://www.w3.org/ns/activitystreams\"" 

#### Get mastodon actor info

    curl -X GET https://mastodon.social/@qwazix -H "Accept: application/activity+json; profile=\"https://www.w3.org/ns/activitystreams\""

#### Get mastodon actor outbox (latest toots)

    curl -X GET https://mastodon.social/users/qwazix/outbox?page=true -H "Accept: application/activity+json; profile=\"https://www.w3.org/ns/activitystreams\""