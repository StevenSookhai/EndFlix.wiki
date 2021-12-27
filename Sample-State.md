```
{
    entities: {
        users: {
            1: {
                id: 1,
                email: 'stevensookhai@gmail.com'
            }
            2:{
               id: 2,
               email: 'stevensookhai100@gmail.com'
            }

        },
        profiles: {
            1: {
                id: 1,
                name: 'Steven',
                userId: 1
            },
            2: {
                id: 2,
                name: 'Steven_100',
                userId: 2
            }
        },
        lists: {
            1: {
                id: 1,
                profileId: 1,
                movieId: 1
            },
            2: {
                id: 2,
                profileId: 2,
                movieId: 2
            }
        },
        movies: {
            1: {
                id: 1,
                title: 'Spider-Man No Way Home',
                description: 'With Spider-Man's identity now revealed, our friendly neighborhood web-slinger is unmasked and no longer able         to separate his normal life as Peter Parker from the high stakes of being a superhero. ',
                genre: Action
            },
            2: {
                id: 2,
                title: 'Demon-Slayer Mugen Train',
                summary: Tanjiro, Nezuko, Zenitsu, and Inosuke board a train to assist the Flame Hashira Kyōjurō Rengoku in his mission to hunt for a demon that has killed many Demon Slayers.,
                genre: Anime
            }
        },
        
    ui: {
        loading: true/false,
        modal: true/false
    },
    session: {
        currentUserId: 1,
        currentProfileId: 1
    },
    errors: {
        login: ['Incorrect credentials'],
        profiles:['Name must be unique']
        lists: ['This movie is exist in your list.']
    }
}
```