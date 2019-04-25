```js
{
    entities: {
        // ----- USERS HERE -----
        users: {
            3: {
                id: 3,
                username: "BObama44",
                email: "forty-four@obama.com",
                curatedPlaylists: [3, 15, 21],
                followedPlaylists: [1, 2, 6, 7],
                followedArtists: [1, 7, 17],
                friends: [1, 6, 15]
            },
            6: {
                id: 6,
                username: "MayorBreedSF",
                email: "the-mayor@sf.gov",
                curatedPlaylists: [2, 4, 10],
                followedPlaylists: [1, 2, 7],
                followedArtists: [7, 11, 17, 25],
                friends: [3, 7, 8, 14, 17]
            },
            15: {
                id: 15,
                username: "curry30",
                email: "splash-bro1@gswarriors.com",
                curatedPlaylists: [1, 2, 6, 7],
                followedPlaylists: [1, 2, 6, 7],
                followedArtists: [7, 11, 17, 25],
                friends: [3, 6, 14, 15, 17]
            }
        },
        // ----- ARTISTS HERE -----
        artists: {
            7: {
                id: 7,
                name: "E-40",
                albums: [21, 45, 78]
                // maybe - followers: []
            },
            11: {
                id: 11,
                name: "The Greatful Dead",
                albums: [2, 5, 6]
            },
            17: {
                id: 17,
                name: "G-Eazy",
                albums: [25, 56, 85]
            }
            },
            25: {
                id: 25,
                name: "Santana",
                albums: [23, 33, 89]
            }
            },
            34: {
                id: 34,
                name: "Mac Dre",
                albums: [1, 13, 27, 41]
            }
        },
        // ----- ALBUMS HERE -----
        albums: {
            21: {
                id: 21,
                artist_id: 7,
                title: "My Ghetto Report Card",
                year: 2006,
                genre: "Hip-hop",
                tracks: [22, 23, 24, 25, 26, 27, 28, 29, 30]
            },
            25: {
                id: 25,
                artist_id: 17,
                title: "The Beautiful & Damned",
                year: 2017,
                genre: "Hip-hop",
                tracks: [41, 42, 43, 44, 45, 46, 47, 48, 49]
            },
            33: {
                id: 33,
                artist_id: 25,
                title: "Supernatural",
                year: 1999,
                genre: "Rock-n-roll",
                tracks: [13, 14, 15, 16, 17, 18, 19, 20]
                }
            },
            41: {
                id: 41,
                artist_id: 34,
                title: "Stupid Doo Doo Dumb",
                year: 1998,
                genre: "Hip-hop",
                tracks: [60, 61, 62, 63, 64, 65, 66, 67, 68]
            }
        },
        // ----- TRACKS HERE -----
        tracks: {
            14: {
                id: 14,
                album_id: 33,
                title: "Smooth (ft. Rob Thomas)"
            },
            22: {
                id: 22,
                album_id: 21,
                title: "Tell Me When to Go (ft. Keak da Sneak)"
            },
            42: {
                id: 42,
                album_id: 25,
                title: "That's A Lot"
            },
            63: {
                id: 63,
                album_id: 41,
                title: "Stupid Doo Doo Dump (ft. Mac Mall & Miami)"
            }
        },
        // ----- PLAYLISTS HERE -----
        playlists: {
            10: {
                id: 10,
                curator_id: 6,
                title: "Yaaayyy Arrreeeaaa",
                tracks: [62, 63, 64, 65, 24, 25, 26, 43, 44, 45]
                // maybe - followers: []
            },
            11: {
                id: 11,
                curator_id: 3,
                title: "Bay Tunes",
                tracks: [34, 35, 12, 5, 6, 39]
            },
            12: {
                id: 12,
                curator_id: 15,
                title: "Gym Jams",
                tracks: [64, 65, 24, 25, 26, 43]
            }
        }
    },
    ui: {
        loading: false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        playlist: ["Playlist name cannot be blank", "Song was already added"]
    },
    session: { 
        currentUserId: 15,
        currentUserName: "curry30"
    }
}