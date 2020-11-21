
- use **NextJs** instead of **Create React App** to bootstrap the project
- use Redux Toolkit
- plan better ahead of time for stable specs because once Redux is in the project, it can grow, but it is a very tedious process to modify any existing code because of all the boilerplate (unless redux toolkit is used ;)
- implement the [Private Route pattern](https://reactrouter.com/web/example/auth-workflow) using the react-router-dom
- Feature-centered directory structure 👍, like it is right now, but for greater coder’s convenience, I would include the redux-related files into the corresponding feature directory.  Right now, they do sit in their own feature directory, but are all sitting inside a `redux` directory, at root level. 
- Test-Driven Development is something I keep on putting to the side, although I periodically dive into the subject, for one day I will adopt the technique, I swear ;)