**Overview of the APIs Endpoints**

|    Modules    |      URLs                        |   Methods Available   |
| ------------- |    -------------                 |    -------------      |
| Authors       |     /authors/                    |GET                    |
| Single Author | /authors/{AUTHOR_ID}/            |GET, POST              |
| Followers     | /authors/{AUTHOR_ID}/followers   |GET    |
| Follower| /authors/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID}|GET, PUT, DELETE
| Post | /authors/{AUTHOR_ID}/posts/{POST_ID} | GET, POST, DELETE|
| Single Post | /authors/{AUTHOR_ID}/posts/ | GET, POST|
| Image Posts | /authors/{AUTHOR_ID}/posts/{POST_ID}/image| GET|
| Comments | /authors/{AUTHOR_ID}/posts/{POST_ID}/comments| GET, POST|
| Like (Posts) | /authors/{AUTHOR_ID}/posts/{POST_ID}/likes| GET|
| Like (Comments)| /authors/{AUTHOR_ID}/posts/{POST_ID}/comments/{COMMENT_ID}/likes| GET|
| Liked | /authors/{AUTHOR_ID}/liked/ | GET|
| Inbox | /authors/{AUTHOR_ID}/inbox/ | GET, POST, DELETE|

## Detailed Endpoint Information

### Authors

* URL: /authors/
* **GET** [local]: retrieve all profiles on the server (paginated)
* Optional Query Parameters:
   * page: page to return
   * size: number of authors per page

* Example Response:
```{
    "type": "authors",
    "page": 1
    "size": 2
    "items":[
        {
            "type":"author",
            "id":"http://127.0.0.1:5454/authors/1d698d25ff008f7538453c120f581471",
            "url":"http://127.0.0.1:5454/authors/1d698d25ff008f7538453c120f581471",
            "host":"http://127.0.0.1:5454/",
            "displayName":"Greg Johnson",
            "github": "http://github.com/gjohnson",
            "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
        },
        {
            "type":"author",
            "id":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
            "host":"http://127.0.0.1:5454/",
            "displayName":"Lara Croft",
            "url":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
            "github": "http://github.com/laracroft",
            "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
        }
    ]
}
```

### Single Author
* URL: /authors/{AUTHOR_ID}
* **GET** [local]: retrieve AUTHOR_ID’s profile

* Example Response:

```
{
   "type":"author",
   "id":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
   "host":"http://127.0.0.1:5454/",
   "displayName":"Lara Croft",
   "url":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
   "github": "http://github.com/laracroft",
   "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
}
```
* **POST:** Update the author’s profile. Expects to receive a JSON-formatted author profile.

***

### Posts
* URL: /authors/{AUTHOR_ID}/posts/
* **GET** [local]: get the recent posts from author AUTHOR_ID (paginated)
* Optional Query Parameters:
   * page: page to return
   * size: number of authors per page
* Example Response:

```
{
   "type":"post",
   "page": 1,
   "size": 5,
   "title":"A post title about a post about web dev",    
   "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e",
   "source":"http://lastplaceigotthisfrom.com/posts/yyyyy",
   "origin":"http://whereitcamefrom.com/posts/zzzzz",
   "description":"This post discusses stuff -- brief",
   "contentType":"text/plain",
   "content":"Some Content",
   "author":{
	"type":"author",
	"id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
	"host":"http://127.0.0.1:5454/",
	"displayName":"Lara Croft",
	"url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
	"github": "http://github.com/laracroft",
	"profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
   },
   "categories":["web","tutorial"],
   "count": 1023,
   "comments":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments",
   "commentsSrc":{
        "type":"comments",
        "page":1,
        "size":5,      
        "post":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e",  
        "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments",
        "comments":[
            {
		  "type":"comment",
                  "author":{
                      "type":"author",
                      "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                      "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                      "host":"http://127.0.0.1:5454/",
                      "displayName":"Greg Johnson",
                      "github": "http://github.com/gjohnson",
                      "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
                },
                "comment":"Sick Olde English",
                "contentType":"text/markdown",
                "published":"2015-03-09T13:07:04+00:00",          
                "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments/f6255bb01c648fe967714d52a89e8e9c"
            }
        ]
   }
   "published":"2015-03-09T13:07:04+00:00",
   "visibility":"PUBLIC",
   "Unlisted":false
}
```
* **POST [local]:** create a new post but generate a new id

### Single Post
* URL: /authors/{AUTHOR_ID}/posts/{POST_ID}/
* **GET** [local]: get the post whose id is POST_ID
* Example Response:

```
test
```
* **POST [local]:** update the post whose id is POST_ID (_authenticated_)
* **DELETE [local]:** remove the post whose id is POST_ID
* **PUT [local]:** create a post where its id is POST_ID

### Comments:
* URL: /authors/{AUTHOR_ID}/posts/{POST_ID}/
* **GET** [local]: get the list of comments of the post whose id is POST_ID (_paginated_)
* Example Response:
'''test''''
* **POST:**add comment to the post with POST_ID

### Likes (Post)
* URL: /authors/{AUTHOR_ID}/posts/{POST_ID}/likes
* **GET** [local]: retrieve a list of likes from other authors on AUTHOR_ID’s post POST_ID
* Example Response:
'''test''''

### Likes (Comment)
* URL: /authors/{AUTHOR_ID}/posts/{POST_ID}/comments/{COMMENT_ID}/likes
* **GET** [local]: retrieve a list of likes from other authors on AUTHOR_ID’s post-POST_ID's comment-COMMENT_ID
* Example Response:
'''test''''
* **POST:**add comment to the post with POST_ID
