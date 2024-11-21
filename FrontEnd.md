# The key files and functions for the Frontend code
## [App.js](https://github.com/NCSU-CSC-510-F2024/PopcornPicks/blob/master/frontend/src/App.js)
### App()
This is the root component of the React application. It renders the main structure of the app and includes routing for different pages like landing page, login, signup, search, and watchlist.
## [index.js](https://github.com/NCSU-CSC-510-F2024/PopcornPicks/blob/master/frontend/src/Index.js)
### index()
This file is responsible for rendering the root component (App) into the DOM. It uses ReactDOM.createRoot() to initialize the React app and inject it into the root element in index.html.
## [apiCalls.js](https://github.com/NCSU-CSC-510-F2024/PopcornPicks/blob/master/frontend/src/apiCalls.js)
### api
An axios instance is created. It also includes an interceptor that attaches the JWT token from localStorage to the Authorization header for each request, if the token exists.
### loginUser(username, password)
Sends a POST request to the /login endpoint with the username and password to authenticate the user. The response contains a JWT token.
### createUser(username, password)
Sends a POST request to the /createUser endpoint with the username and password to create a new user. The response contains the created user data.
### searchMovies(term)
Sends a POST request to the /search endpoint with a search term. It uses FormData to send the term in a multipart form format. The response contains search results for movies matching the term.
### predictMovies(movieList)
Sends a POST request to the /predict endpoint with a list of movies. The response contains predicted movie recommendations based on the provided movie list.
### addToWatchlist(imdbID)
Sends a POST request to the /addtoWatchlist endpoint with an IMDb ID to add a movie to the user's watchlist. The response confirms whether the movie was successfully added.
### getWatchlist()
Sends a GET request to the /getWatchlist endpoint to retrieve the current user's watchlist. The response contains all movies in the user's watchlist.
### deleteFromWatchlist(imdbID)
Sends a DELETE request to the /deleteFromWatchlist endpoint with an IMDb ID to remove a movie from the user's watchlist. The response confirms whether the movie was successfully removed.
### getWallData()
Fetches the reviews from the wall database
### addReview()
Adds a review to the wall
## [AuthContext.js](https://github.com/NCSU-CSC-510-F2024/PopcornPicks/blob/master/frontend/src/AuthContext.js)
### AuthContext
A React context (AuthContext) is created to manage and share authentication state (JWT token) across the application. This context allows components to access and modify the user's authentication status.
### AuthProvider({ children })
This component is responsible for providing authentication-related state and functions (like login and logout) to the rest of the app. It uses React's useState to store the JWT token and useEffect to load any existing token from localStorage when the app is first loaded.
### useAuth()
A custom hook that allows any component to easily access the authentication context by calling useAuth(). Components can use this hook to get the current token or call login/logout functions.
## [components](https://github.com/NCSU-CSC-510-F2024/PopcornPicks/blob/master/frontend/src/components)
This folder contains all the core React components that are used to build the UI of the application. Each component handles a specific part of the user interface or functionality.

### [LandingPage.js](https://github.com/NCSU-CSC-510-F2024/PopcornPicks/blob/master/frontend/src/components/LandingPage.js)
**`LandingPage()`**  
Renders the landing page of the application. This page includes an introduction and a "Get Started" button.

### [Loader.js](https://github.com/NCSU-CSC-510-F2024/PopcornPicks/blob/master/frontend/src/components/Loader.js)
**`Loader()`**  
Displays a loading spinner or animation while data is being fetched or processed in various parts of the app.

### [login.js](https://github.com/NCSU-CSC-510-F2024/PopcornPicks/blob/master/frontend/src/components/login.js)
**`LoginForm()`**  
Renders a form for users to log in by entering their username and password. Upon submission, it triggers authentication logic via `AuthContext`.

### [NavBar.js](https://github.com/NCSU-CSC-510-F2024/PopcornPicks/blob/master/frontend/src/components/NavBar.js)
**`NavBar()`**  
Renders the navigation bar of the application, which includes links to different sections like "Home", "Search", "Watchlist", "Signup" and "Login."

### [ProtectedRoute.js](https://github.com/NCSU-CSC-510-F2024/PopcornPicks/blob/master/frontend/src/components/ProtectedRoute.js)
**`ProtectedRoute({ children })`**  
A higher-order component that restricts access to certain routes based on user authentication status. If a user is not logged in, they are redirected to the login page.

### [RecommendedMovies.js](https://github.com/NCSU-CSC-510-F2024/PopcornPicks/blob/master/frontend/src/components/RecommendedMovies.js)
**`RecommendedMovies()`**  
Displays a list of recommended movies based on user preferences or watch history. It fetches recommendations from an API and renders them in a grid format. Users can also add movies to their watchlist.

### [Register.js](https://github.com/NCSU-CSC-510-F2024/PopcornPicks/blob/master/frontend/src/components/Register.js)
**`RegisterForm()`**  
Renders a form for new users to create an account by providing necessary details like username and password.

### [SearchMovies.js](https://github.com/NCSU-CSC-510-F2024/PopcornPicks/blob/master/frontend/src/components/SearchMovies.js)
**`SearchMovies()`**  
This component allows users to search for movies, select up to 5 movies, and get personalized recommendations.

### [SelectedMovies.js](https://github.com/NCSU-CSC-510-F2024/PopcornPicks/blob/master/frontend/src/components/SelectedMovies.js)
**`SelectedMovies()`**  
Displays details about selected movies, such as title, genre, and description. 

### [Watchlist.js](https://github.com/NCSU-CSC-510-F2024/PopcornPicks/blob/master/frontend/src/components/Watchlist.js)
**`Watchlist()`**  
Displays a list of movies that have been added to the user's watchlist. It allows users to manage their watchlist by removing movies or viewing details. 

### [Home.js](https://github.com/NCSU-CSC-510-F2024/PopcornPicks/blob/master/frontend/src/components/Home.js)
**`Home()`**
Automatically fetches movie recommendations based on the user's watchlist

### [Wall.js](https://github.com/NCSU-CSC-510-F2024/PopcornPicks/blob/master/frontend/src/components/Wall.js)
**`Wall()`**
Displays a list of user created movie reviews

### [Review.js](https://github.com/NCSU-CSC-510-F2024/PopcornPicks/blob/master/frontend/src/components/Review.js)
**`Review()`**
Handles creation and submission of user reviews