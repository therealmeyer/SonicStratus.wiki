```javacript
   { 
     entities: {
       songs: {
         3: {
           id: 3,
           title: 'God's Plan',
           year: '2018',
           album_image_url: 'album.com',
           user_id: 1,
           comment_ids: [5,6]
           }
       }
       users: {
         1: {
           id: 1, 
           username: 'drake',
           profile_image_url: 'profileimage.com',
           header_image_url: 'headerimage.com',
           song_ids: [2,3]
         }
       }
       comments: {
         5: { 
           id: 5,
           body: 'comment',
           song_id: 3,
           user_id: 1,
         }
       }
     }
     ui: {
       loading: true/false
     },
     errors: {
       session: ["Incorrect username/password combination"],
       uploadForm: ["Invalid format"]
     }
     session: {
       currentUser: {
         id: 1,
         username: 'therealmeyer',
         profile_image_url: 'profileimage.com',
         header_image_url: 'headerimage.com'
       }
     }
    }
```