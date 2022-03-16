- [**Micro Frontends / micro services**](https://micro-frontends.org/) : each part of the layout (header, sidebar, body, pages, and footer) are containers that all live independently of each other.  As such, they fetch the data they need and feed it to the children which compose their own branch of the components tree. Provides better separation of concerns, enhances code maintainability, and enables infinite scaling of features.

- [**Flux Architecture**](https://dev.to/boostup/the-flux-architectural-pattern-using-usereducer-the-context-api-and-sagas-8ie) : Redux + Sagas for efficient state management & and fine grain control on side effects processing such as async actions (ie fetching remote data from the API). Provides better separation of concern, enhances the system predictability, promotes code maintainability and performance through immutability patterns, one-way data flows by dispatching actions handled centrally, and by memoization of state selectors.  Also greatly contributes to infinite scaling of features.

- **Functional programming & react hooks**:  components are for the great majority pure functions. Side effects are handled using hooks. Both make for a more predictable system.  Allows to take full advantage of what ES6 and higher JavaScript has to offer : currying, generator functions, passing functions as props, composability, encapsulation, code reusability. Provides better separation of concerns and enhances code maintainability and performance through higher order & first order functions, lazy instantiation, chaining, piping and filtering.

- **Fine-grain exception handling** : Any exception thrown during runtime, including API calls exceptions, are handled gracefully and in a user-friendly fashion.

- **Spotify API**
    - Spotify Auth Code Flow
<a title="Spotify Auth Code Flow" href="https://imgbb.com/RPSQ6mk"><img src="https://i.ibb.co/q9nmgf3/Spotify-Authorization-Code-Flow.png" alt="Spotify-Authorization-Code-Flow" border="0"></a><p><a href="https://developer.spotify.com/documentation/general/guides/authorization/code-flow/">Source</a></p>
    - integration of **Web API** & **PlaybackState SDK** (in Beta as I write this on 20/11/2020)

- Responsive design and touch friendly

- **PWA** : has offline capabilities such as CRUD operations on playlists which synchronize with the realtime cloud-based Firestore 
