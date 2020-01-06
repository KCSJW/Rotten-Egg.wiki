```js
{
  entities: {
      users : {
            "1" : {
                id : "1",
                name : "User 1",
                top_critic : true,
                reviews_id : [1]
            },
            "user2" : {
                username : "user2",
                name : "User 2",
                top_critic : true,
                reviews : ["reviews2"]
            },
            "user3" : {
                username : "user3",
                name : "User 3"
                top_critic : false,
                reviews : []
            }
        },
    }
    movies : {
            "movie1" : {
                id : "1",
                title : "......",
                year : "2000",
                avg_rating : "100"
                reviews : ["reviews1"]
            },
            "movie2" : {
                id : "2",
                title : "......",
                year : "2001",
                avg_rating : "100"
                reviews : ["reviews2"]
            }
        },
    },
    reviews : {
            "reviews1" : {
                id : "1",
                body : ".....",
                rating : "100",
                author_id : "1",
                movie_id : "1",
            },
            "reviews2" : {
                id : "2",
                body : ".....",
                rating : "100"
                author_id : "2",
                movie_id : "2",
            }
        },
  errors: {  <-----not nest in entities
           login: ["Incorrect username/password combination"],
           review: ["Body cannot be blank"]
      },
      ui: {
          modal: null
      },
      session: {
          current_user{
                id: 1,
                username: "user1"
               }
       },
   }
}
```