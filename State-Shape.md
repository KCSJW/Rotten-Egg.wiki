{
   users : {
        byId : {
            "user1" : {
                username : "user1",
                name : "User 1",
                top_critic : true,
                reviews : ["reviews1"]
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
        allIds : ["user1", "user2", "user3"]
    }
    movies : {
        byId : {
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
        allIds : ["movie1", "movie2"]
    },
    reviews : {
        byId : {
            "reviews1" : {
                id : "1",
                body : ".....",
                rating : "100"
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
        allIds : ["reviews1", "reviews2"]
    },
}