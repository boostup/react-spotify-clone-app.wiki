for Roadmap v2 (additional features), [check this page](https://github.com/boostup/react-spotify-clone-app/wiki/Roadmap-v2)

## Responsive Design - table of progress

For details on responsive breakpoints, check [this page](https://material-ui.com/customization/breakpoints/#default-breakpoints) on the material-ui documentation.

| Section | small screens up to 600px  | medium screens up to 1280px  | higher resolution screens |
|---------|:-------:|:-------:|:-------:|
|  Header | x  | x  |x  |
|  Sidebar| x | x  |x  |
|  Footer | x  | x  |x  |
|  Remote Control |   | x  |x  |
|  Remote Control Error Msg| x  | x  |x  |
|  Login page | x  | x  |x  |
|  Home page | x  |  x |x  |
|  Featured page | x  | x  |x  |
|  Item page | x  | x  |x  |
|  Not found page | x  | x  |x  |
|  Search page | x  | x  |x  |
|  User Lib page | x  | x  |x  |

## Mobile, Tablet & Touch

App to be fully functional on mobile and tablet through responsive design

- [ ] hover states: remove all hover states for playlist and album covers, tracks, etc 
- [ ] have the virtual keyboard NOT appear on search page if search results are already in the page
- [x] clicking on the header scrolls back to top

## About navigation
- [x] private routes
- [x] getting onto a new page must systematically scroll the `Body` component back to top 

## Header
- [x] have the header background be totally transparent at load, and when scrolling, have a smooth animation to provide a translucide BG => https://stackoverflow.com/questions/29725828/update-style-of-a-component-onscroll-in-react-js

## Home page
 - [x] the user's recent tracks, 
 - [x] the user's top tracks, 
 - [x] the user's saved tracks

## Footer

When a track is clicked and none of the user's devices are active, the spotify api throws an exception with the following message : "status" : 404,↵    "message" : "Player command failed: No active device found" 
  - [x] leverage this exception to contextually explain to the user that: 
        - [x] Spotify must be playing music in some other device, using the same account they signed in, into my app
        - [x] Also explain that Spotify account type must be premium (restricted by Spotify commercial policy and enforced through API response)
    - [x] will display the message to the user at that point, meaning, when any of the remote control button are pressed and an exception is thrown by the API.
    - [x] Must modify code because currently the message is displayed only when PLAY button is pressed (in `SpotifyRemoteControl` component)

### Search Page

- [x] User types search terms in the search field
- [x] Results will be displayed for Albums, Artists and Playlists 

#### Album Results
- [x] Clicking on an album navigates to the `ItemPage` component => `/album/:id`

#### Artists Results
- [x] Clicking on an artist navigates to the **artist's page on Spotify direclty**

#### Playlists Results
- [x] Clicking on an playlist navigates to the ~~`PlaylistPage`~~ `ItemPage` component => `/album/:id`

## Sidebar

- [x] ellipsis for playlists names (materialUI )
- [x] clicking on `home` icon => navigates to ~~`PlaylistPage`~~  `HomePage` component
- [x] clicking on `search` icon => navigates to `SearchPage`
- [x] clicking on `library` icon => Library Page
- [x] clicking on a playlist => navigates to ~~`PlaylistPage`~~ `ItemPage` component

## `ItemPage` component

This component must be composed of :

  - [x] ~~`PlaylistBanner`~~ `ItemBanner` component
  - [x] ~~`PlaylistToolbar`~~ `ItemToolbar` component
  - [x] `TrackList` component

## `ItemToolbar`component

### Play Icon 
Clicking this icon starts playing the playlist or album on display :
- [x] from a randomly selected track if shuffle is actived
- [x] from first track of list otherwise

### Heart Icon toggle

#### in `ItemPage` >  `ItemToolbar`

- [x] __If Item on display is a **playlist** __, clicking on this toggle follows/unfollows it (according to the Spotify API)
    - [x] is owner -> don't diplay heart
    - [x] if not owner -> isFollower : yes/ no => determine the status of the heart toggle

    - [x] when playlist is followed, it must appear in the list of user's playlist (sidebar & user library)

- [x] __if Item on display is an **album** __, clicking on this toggle saves/unsaves it (according to the Spotify API)

- [x] animate the heart svg on toggle ? 

#### in `TrackRow`
- [x] click on the heart toggle to place the track in the `saved tracks` list

## `TrackList` component

- [x] displays the tracks of the playlist or album on display

## `TrackRow` component
From any page that displays tracks, users can :
- [x] click the track to start playing it
    - [ ] loads it in the Track area of the remote control 
- [x] click on the more icon to choose an action 

### More Icon actions 

In order top-bottom: 
- [x] Add to queue
- [x] create new `featured` page 
    - [x] display track title radio was based on
    - [x] section to display the list of recommended tracks

## `UserLibraryPage`
- this page displays:
    - [x] a list of user's playlists (created + followed playlists)
    - [x] a list of user's saved albums

- [x] Clicking on a playlist or an album => navigates to `ItemPage` component

## `ItemCover` component

- [x] Each is the typical squared cover presentation [like here](https://open.spotify.com/collection/playlists)

## About Logging In 

- [x] Once the user is connected, the fact that they are signed in must persist even after a browser tab closed/re-opened
- [x] Handle Spotify access token expiry => every time a new page is navigated to, token validty is checked, resulting to a redirection to the login page when invalid, providing a  friendly "session expired" type of message to the user.

## Log Out

- [x] The user must be able to disconnect
  - [x] redirects to the Log In page upon logging out

## Page not found
- [x] [this spotify page not found](https://open.spotify.com/dashboard/applications) is really cool

## Loader
- [x] Use [this animation](https://codepen.io/b00stup/pen/jOrxxQy) 
     - [x] once per session only
- [x] Use only the logo part of this animation has the loader while components are fetching remote data



