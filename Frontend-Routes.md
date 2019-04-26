Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component)
    * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/browse/featured`
  * `PlaylistIndex`
  * `PlaylistIndexItem`
  * `RecentlyPlayedIndex`
  * `RecentlyPlayedIndexItem`
* `/browse/podcasts`
  * `PodcastIndex`
  * `PodcastIndexItem`
  * `PodcastCategoryIndex`
  * `PodcastCategoryIndexItem`
* `/browse/charts`
  * `ChartsIndex`
  * `ChartsIndexItem`
* `/browse/genres`
  * `GenresIndex`
  * `GenresIndexItem`
* `/browse/newreleases`
  * `NewReleaseIndex`
  * `NewReleaseIndexItem`
* `/browse/discover`
  * `DiscoverIndex`
  * `DiscoverIndexItem`
* `/search/recent` (will populate recent searches)
  * `SearchIndex`
  * `SearchIndexItem`
* `/collection/playlists`
  * `PlaylistFollowedIndex`
  * `PlaylistFollowedIndexItem`
* `/collection/made-for-you`
  * `MadeForYouIndex`
  * `MadeForYouIndexItem`
* `/collection/tracks`
  * `TrackIndex`
  * `TrackIndexItem`
* `/collection/albums`
  * `AlbumIndex`
  * `AlbumIndexItem`
* `/collection/artists`
  * `ArtistIndex`
  * `ArtistIndexItem`
* `/collection/podcast`
  * `PodcastIndex`
  * `PodcastIndexItem`
* `/playlist/:id`
  * `PlaylistShow`
* `/album/:id`
  * `AlbumShow`
* `/artist/:id`
  * `ArtistShow`
* `/podcast/:id`
  * `PodcastShow`
* `/view/:genre` (genre show page)
  * `GenrePlaylistIndex`
  * `GenrePlaylistIndexItem`
  * `GenreArtistIndex`
  * `GenreArtistIndexItem`
