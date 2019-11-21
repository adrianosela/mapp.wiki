# API Calls

## User calls:
* ### GET /user
  * Input: `request.query = ?email="user email"`
  * Output: `User Object`
* ### GET /user/me
  * Input: `User Token`
  * Output: `User Object`
* ### GET /user/followers
  * Input: `User Token`
  * Output: `[ { "id": "user id", "name": "user name" } ]`
* ### GET /user/following
  * Input: `User Token`
  * Output: `[ { "id": "user id", "name": "user name" } ]`
* ### GET /user/pending
  * Input: `User Token`
  * Output: `[ { "id": "event id", "name": "event name" } ]`
* ### POST /user/declineInvite
  * Input: `User Token, request.body = { "eventId": "Event Id of invitation" }`
  * Output: `"Successfully removed event invite"`
* ### GET /user/subscribed
  * Input: `User Token`
  * Output: `[ { "id": "event id", "name": "event name" } ]`
* ### GET /user/created
  * Input: `User Token`
  * Output: `[ { "id": "event id", "name": "event name" } ]`
* ### POST /user/follow
  * Input: `User Token, request.body = { "userToFollowId": "user id to follow" }`
  * Output: `"Successfully followed requested user"`
* ### POST /user/unfollow
  * Input: `User Token, request.body = { "userToUnfollowId": "user id to unfollow" }`
  * Output: `"Successfully unfollowed requested user"`
* ### POST /user/subscribe
  * Input: `User Token, request.body = { "eventIds": [ "event ids to subscribe to" ] }`
  * Output: `[ "event ids that user successfully subscribed to" ]`
* ### POST /user/unsubscribe
  * Input: `User Token, request.body = { "eventIds": [ "event ids to unsubscribe from" ] }`
  * Output: `[ "event ids that user is still subscribed to" ]`
* ### GET /user/search
  * Input: `request.query = ?username="user's name or email to search for"`
  * Output: `[ { "id": "user id", "name": "user name", "friend": bool } ]`

## Event Calls
* ### GET /event
  * Input: `request.query = ?id="event id to query for"`
  * Output: `Event Object`
* ### POST /event
  * Input: `User Token,`
            `request.body = { "name": "event name", "description": "event description", "latitude": "event latitude", "longitude": "event longitude", "startTime": "start time of event", "endTime": "end time of event", "public": boolean, "invited": ["Array of invited users"], "categories": ["Array of event categories"] }`
  * Output: `{ "message": "Event created successfully", "data": { "eventId": "created event id" } }`
* ### PUT /event
  * Input: `User Token, request.body = { "eventId": "id of event to update", "event": { "Updated Event Object (should contain at least fields from POST)" } }`
  * Output: `Updated Event Object`
* ### DELETE /event
  * Input: `User Token,``request.query = ?id="event id to delete"`
  * Output: `{ "message": "Event deleted successfully", "data": { "eventId": "deleted event id" } }`
* ### GET /event/announcements
  * Input: `request.query = ?id= "event id to get announcements for"`
  * Output: `Announcement Object`
* ### POST /event/announcement
  * Input: `request.body = { "eventId": "id of event", "message": "announcement message" }`
  * Output: `{ "Announcement created successfully" }`
* ### POST /event/invite
  * Input: `request.body = { "eventId": "id of event", "invited": [ "id of invited user" ] }`
  * Output: `{ "message": "Event updated with invited users", "data": { "eventId": "updated event id" } }`
* ### GET /event/find
  * Input: `request.query = ?longitude="search longitude"&latitude="search latitude"&radius="search radius in meters"`
  * Output: `[ "event objects  + user relevance field (created, invited, public, subscribed) within specified location and radius" ]`
* ### GET /event/search
  * Input: `User Token, request.query = ?eventName="substring of event name"&categories="category filters entered by user"` (categories are not required) 
  * Output: `[ "event objects that match substring of event name" ]` (Only events that the user is allowed to see are returned i.e. are public, he is the creator, he follows it, or he was invited)