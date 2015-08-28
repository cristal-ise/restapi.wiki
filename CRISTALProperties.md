
| Property | Description | Default value |
|----------|-------------|---------------|
| REST.allowWeakKey | The Handler will generate an AES-256bit key by default, though Java limits to 128-bit by default. This must be set true to allow fallback to a 128-bit key where unlimited crypto hasn't been enabled. | false | 
| REST.requireLoginCookie | Prevent access unless logged in. Otherwise, all operations not requiring an Agent are allowed (data access) | true |
| REST.loginCookieLife | Maximum age of the login cookie, in seconds | 0 (no expiry) |
| REST.DefaultBatchSize | Default maximum size of a returned list if not specified | (depends on list type) |
| REST.Job.DefaultBatchSize | Sets default Job result size | 20 |
| REST.Event.DefaultBatchSize | Sets default Event result size | 20 |
| REST.URI | The endpoint to listen on, if using embedded Grizzly | http://localhost:8081/ |
