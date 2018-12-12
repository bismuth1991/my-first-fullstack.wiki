```js
{
  entities: {
    songs: {
      1: {
        id: 1,
        title: "Beat it",
        artistId: 1,
        albumId: 1,
      },
      2: {
        id: 2,
        title: "The Day You Went Away",
        artistId: 3,
        albumId: 2,
      },
    },

    artist: {
      1: {
        id: 1,
        name: "Michael Jackson",
      },
      2: {
        id: 2,
        name: "M2M",
      },
    },

    albums: {
      1: {
        id: 1,
        name: "Thriller",
      },
      2: {
        id: 2,
        name: "The Best of M2M",
      },
    },

    tags: {
      1: {
        id: 1,
        name: "pop",
        toggle: true,
      },
      2: {
        id: 2,
        name: "90s",
        toggle: false,
      },
      3: {
        id: 3,
        name: "rock",
        toggle: false,
      },
      //ALL the tags will be preloaded
      //Don't know yet if taggings should be included since the search and filtering are handled by the backend
    },

    //Playlists, songPlaylists and corresponding songs will be prefetch when user logs in 
    playlists: {
      1: {
        id: 1,
        name: "Michael Jacksion rocks!",
      },
    },

    songPlaylists: {
      1: {
        songId: 1,
        playlistId: 1,
      },
      2: {
        songId: 2,
        playlistId: 1,
      },
    },

    searchBar: {
      songs: [],
      artists: [],
      albums: [],
    },
  },

  ui: {
  },

  session: {
    currentUserId: 1,
    currentUserEmail: "bao@aa.io",
    audioPlayer: {
      currentlyPlayingSongId: 2,
      songLists: [1, 2],
    },
  },

  errors: {
    session: [],
  },
}