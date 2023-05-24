```js
{
    entities: {
        users: {
            4: {
                id: 4,
                email: bob@bobbity.com,
                title: "Instructor at Snap Academy",
                Bio: "Don't get me angry because I'll snap",
            },
            11: {
                id: 11,
                email: proworker@nogames.com,
                title: "Currently unemployed" ,
                Bio: "Quit gaming 4 months ago looking for a job now!",
            }
        },
        comments: {
            2: {
                id: 2,
                body: "Congratulations!!",
                post_id: 17,
                commenter_id: 4,
            }
        },
        posts: {
            49: {
                id: 49, 
                body: "This new Zelda game is looking a little too good though..",
                author_id: 11,
            }
        },
        ui: {
            loading: true/false,
            modal: true/false
        },
        errors: {
            login: ["Incorrect username or password"],
            post: ["Post cannot be blank"],
        },
        session: { currentUserId: 11 }
    }
}
```
