## Users
| Column Name   | Data Type |    Details          |
|---------------|-----------|---------------------|
|       id      | Integer   | PK, Not Null        |
|      email    | String    | Not Null, Unique    |
|   username    | String    | Not Null, Unique    |
| hashedPassword| String    | Not Null            |
| firstName     | String    | Not Null            |
| lastName      | String    | Not Null            |
- movie_id references movies table
- collection_id references collections table
- review_id references reviews table

***

## Reviews
| column name 	| data type 	| details      	|
|-------------	|-----------	|--------------	|
| id          	| integer    	| PK, NOT NULL 	|
| rating      	| integer   	|              	|
| comment     	| text     	| NOT NULL     	|
| userId      	| integer    	| FK, NOT NULL 	|
| movieId       | integer       | FK, NOT NULL  |
- userId references Users table
***
### Movies
| column name | data type    | details      |
|-------------|--------------|--------------|
| id          | integer       | PK, Not Null |
| title       | string       | Not Null     |
| genre       | string       | Not Null     |
| actors      | string       | Not Null     |
| director    | string       | Not Null     |
| avgRating  | decimal(2,1)  |              |
| description | text         | Not Null     |
- favoritesId references favorites table
***
### Collections 
| Column Name | Data Type | Details      |
|-------------|-----------|--------------|
| id          | Integer   | PK, Not Null |
| name        | string    | Not Null     |
| userId      | Integer   | Not Null     |


***
### Favorites
| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | PK, Not Null |
| movieId     | integer   |              |
| userId      | integer   | Not Null     |
- userId references Users table

### Viewed
| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | PK, Not Null |
| movieId     | integer   |              |
| userId      | integer   | Not Null     |
- userId references Users table