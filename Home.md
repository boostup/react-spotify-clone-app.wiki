## App Technical Characteristics
- [**Micro Frontends / micro services**](https://micro-frontends.org/) : each part of the layout (header, sidebar, body, pages, and footer) are containers that all live independently of each other.  As such, they fetch the data they need and feed it to the children which compose their own branch of the components tree. Provides better separation of concerns, enhances code maintainability, and enables infinite scaling of features.

- [**Flux Architecture**](https://dev.to/boostup/the-flux-architectural-pattern-using-usereducer-the-context-api-and-sagas-8ie) : Redux + Sagas for efficient state management & and fine grain control on side effects processing such as async actions (ie fetching remote data from the API). Provides better separation of concern, enhances the system predictability, promotes code maintainability and performance through immutability patterns, one-way data flows by dispatching actions handled centrally, and by memoization of state selectors.  Also greatly contributes to infinite scaling of features.

- **Functional programming & react hooks**:  components are for the great majority pure functions. Side effects are handled using hooks. Both make for a more predictable system.  Allows to take full advantage of what ES6 and higher JavaScript has to offer : currying, generator functions, passing functions as props, composability, encapsulation, code reusability. Provides better separation of concerns and enhances code maintainability and performance through higher order & first order functions, lazy instantiation, chaining, piping and filtering.

- **Fine-grain exception handling** : Any exception thrown during runtime, including API calls exceptions, are handled gracefully and in a user-friendly fashion.

- **Spotify Login** + integration of **Web API** & **PlaybackState SDK** (in Beta as I write this on 20/11/2020)

## What I would do differently
- use **NextJs** instead of **Create React App** to bootstrap the project
- use Redux Toolkit
- plan better ahead of time for stable specs because once Redux is in the project, it can grow, but it is a very tedious process to modify any existing code because of all the boilerplate (unless redux toolkit is used ;)
- implement the [Private Route pattern](https://reactrouter.com/web/example/auth-workflow) using the react-router-dom
- Feature-centered directory structure 👍, like it is right now, but for greater coder’s convenience, I would include the redux-related files into the corresponding feature directory.  Right now, they do sit in their own feature directory, but are all sitting inside a `redux` directory, at root level. 
- Test-Driven Development is something I keep on putting to the side, although I periodically dive into the subject, for one day I will adopt the technique, I swear ;)