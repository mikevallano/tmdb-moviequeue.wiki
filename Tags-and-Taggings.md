# Tags and Taggings

Tags have their own table that only has a name column.

Taggings is the join table between Tags, Movies, and Users.

Since tags can be added to any movie, whether or not it is in the database, the taggings_controller checks if the movie is in the database or not, and adds it if needed. 

The taggings_controller only has create and destroy methods, because no others are needed. 

There is no tags_controller because the tag creation happens when a tag is assigned, processed through the taggings_controller, and created in the Taggings.rb model.