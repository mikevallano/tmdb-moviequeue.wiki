# Ratings and Reviews

Users can only have one rating per movie, and one review per movie. Some similar sites allow multiple ratings and reviews, but we felt this wasn't the way to go. 

This is trivial, and could be changed if there was a good reason, but with the ability to add multiple _screenings_ for a movie, we felt that was the better way to track viewing and comments over time.

We also felt that a user should only review/rate a movie if they've actually seen the movie (marked it as watched). Therefore, the buttons to review/rate a movie only appear of the movie has been marked as watched. This is not locked down in the controller, because if someone really wants to go through the hassle of rating a movie without watching it by mucking with the URL structure, well then more power to 'em.