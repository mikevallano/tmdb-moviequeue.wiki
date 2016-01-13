The TMDB handler is located at lib/tmdb_handler.rb.

For the movie_more action, the instance variables are defined in the tmdb_handler and called in the view. 

For searches that iterate API results (such as movie_search, discover_search or actor_search), the view parses the API results directly.