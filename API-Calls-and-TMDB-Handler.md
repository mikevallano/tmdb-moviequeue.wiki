# API Calls and TMDB Handler

The data for this project is provided by [TMDb](https://www.themoviedb.org/documentation/api). These API calls are routed through the tmdb_controller, and then parsed in the tmdb_handler, located in a module at lib/tmdb_handler.rb.

There are various Classes that live in the /models folder that handle additional parsing. For example, when a user searches for a movie by title, movie_search.rb parses the results, checks if the movie is already in the database or not, and then creates an instance variable @movies, which is used in the view to iterate through search results, whether or not the movie is already in the database or not.

The Movies table holds most of the data on the movie, since movie data is static. However, people (actors, directors), are not stored in the database, and the site retrieves the latest data from the API each time a person is searched.

`$ tester`