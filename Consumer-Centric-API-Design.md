# Consumer-Centric API Design
## Notes on [Consumer-Centric API Design](https://github.com/tlhunter/consumer-centric-api-design)

With enough planning and abstraction everything can be represented as CRUD (Create, Read, Update, Delete).
API architecture starts with your database schema and your application's functionality.
API-first development takes this into account, but if you have to add an API, you'll need to do more abstraction.
In simple terms:
Database table : Collection
Database row : Resource
However in the real world this isn't often the case.

Some examples of functionality that you probably shouldn't ever expose via your API:
- create or delete user account
- modify data shared between many accounts

Sometimes a single resource may represent multiple tables; however if multiple resources are tied to a single table, you might not have a great DB design.

Examples of Abstraction:
A service that creates notifications using either text or email

- POST /notifications
request:
{
  "user_id" : 12,
  "message" : "hello world"
}

response:
{
  "id" : 1000,
  "user_id" : 12,
  "message" : "hello world",
  "medium" : "email",
  "created" : "<timestamp>"
}

Here, the method used (text/email) is abstracted away from the Consumer.
The creation of the notification object is abstracted into performing an action: POSTing to notifications.


Bad example:
GET /get_user_preferences/12
{
  "notification_preference": 1
}
- bad name: including the verb "get" is more ambiguous.
- is 12 a user ID, or a user preference ID?
- returns an int: what does that represent?
- do you even need this endpoint? more endpoints is not better

Moar bad:
POST /users/12/send_email
POST /users/12/send_text
{
  "message":"Hello",
  "sent":<timestamp>
}
- still a "verb" endpoint
- biz logic is pushed to consumer (email or text?) What if you GET the preference, but then POST to the other medium (ignore pref)?
- if you create two endpoints with the same request inputs and response outputs -- y tho? 

Good example: GitHub v3
- HTTP verbs used where applicable
- endpoints are nouns
- working with endpoints feels like working with a representation of an object

GET /repos/<user_id>/<repo_id>/notifications
- nitpick: repositories not repos
- otherwise obvious getting notifications for a given repo

Flawed: Twitter v1.1
GET and POST only
endpoint names end up being noun+verb to accomodate this:
POST /statuses/destroy/<status_id>
-- should be DELETE /statuses/<status_id>

POST  /statuses/update_with_media
POST  /statuses/update
Should be combined, media optional

Also, it's not "updating status" -- it's "tweeting". Collection "tweets".

HTTP Message anatomy:
- Request-Line ("POST /v1/foo HTTP/1.1")
- K:V pairs (Headers "Accept: application/json", etc)
For POST/PUT/PATCH: 2 newlines, then body

Response: similar, but starts with Status line ("HTTP/1.1 200 OK")
Response body optional

Entrypoints:
- https://api.example.com/* // Preferred
- https://example.org/api/* // Security implications

HTTPS is pretty much non-negotiable at this point.
using a dedicated subdomain allows "more scalability" -- not sure why though? //TODO
Also allows finer-grained control of cookie sharing between site and API

security: with a subdomain, issues on your main site may not impact the API, leaking credentials

Nice: content at the root:
- if you hit the GH root API url, it returns a listing of endpoints as "URI template"
// A URI Template is a compact sequence of characters for describing a range of Uniform Resource Identifiers through variable expansion.

You could also put info about the currently-authenticated user in the root.