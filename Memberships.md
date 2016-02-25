# Member Lists Functionality 

The list owner (the user that creates the list) can invite other users to be members of that list. The invitation can be sent from the list edit page.

The Invites Controller checks to see if the invitee is already a user, and sends the appropriate email. If the invitee is already a user, they are automatically added as a member of the list, and are sent an email with a link to the list.

If the invitee is not already a user, they are sent an email with a link to sign up first, but they are also added as a member of the list.

Members of a list can add and remove movies from the list, and update the priority.

However, only owners can edit a list and mark it public or not.

## Tags on Member Lists

When a user tags a movie, the movie has that tag across all of the user's lists. However, it is useful for members to see the tags that other members have used to tag the movies on their shared list. 

Therefore, when a user is on the show page of a shared list, that user will see his own tags as well as tags other members of the list have assigned to the movie. However, users can only remove their own tags, so the "x" to delete tags are not shown next to another member's tags. When a user clicks a tag on a shared list, it will only show movies on that list with that tag. This is helpful because it allows users to own their own movies and tags, but that they can see and click on each other's tags while on a shared list.

Furthermore, users will only see other members' tags when they are on that shared list show page. If the movie is also on a user's list that is not shared, only that user's tags will be shown. 