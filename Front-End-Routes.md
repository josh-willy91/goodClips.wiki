# User-facing Routes
---
## `/login`
### Log-in Page
This page displays a log in form
 - `GET /login`
 - `POST /login`
---
## `/signup`
### Sign Up Page
Will display a signup form.
 - `GET /signup`
 - `POST /signup`

---
## `/`
### Landing Page
This page will display all the various collections, as well as a navigation bar with login/signup or logout buttons. Each collection has the option to be opened up and viewed to completion. Logged in users will have access to the "Personal Favorites" collection.
 - `GET /`
---
## `/user/:id`
### User Profile Page
Will display user's profile which includes their bio and their collections.
 - `GET /user/:id`
 ---
## `/movie/:id`
### Movie Description Page
Will display the movie entry (description, title, genre, director, and actors), as well as the reviews regarding the movie which can be edited and deleted as the original poster. 
 - `GET /movie/:id`
 - `POST /movie/:id/review/:id`
 - `PUT /movie/:id/review/:id`
 - `DELETE /movie/:id/review/:id`

## `/search/:searchterm`
### Search Page
Will display the input field as well as the search result.
- `GET /search/:searchterm`

## `/user/collection`
### User Collection page
Will display all the available collections.
- `GET /user/collection/:id`
- `GET /user/collection`
- `PUT /user/collection`

## `/movie/viewed`
### User Viewed movie page
Will display all the movies the user has watched.
- `POST /movie/:id/viewed`
- `DELETE /movie/:id/viewed`








