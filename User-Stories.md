##  Create Tracks:
>
As a logged in user, I want to be able to post new tracks.
> **When I'm on the /tracks/new page:**
> * I can write and submit a new track.
> * So that I can add new tracks for others to learn more about the lyrics and artist.
> * I can write a title for the new track
> * So that others can easily find the track
> * I can add the album cover to the track information
> * To help others find the track more easily and provide more information about the song/artist/album
> * I can provide lyrics and track information such as artist, release date, album, and producers for the new track
> * So that others can learn the lyrics to the song and learn more about the song meaning, production, and artist
##  Viewing Tracks
>
As a logged in user, I want to be able to view a selection of the most recent tracks.
> **When I'm on the /tracks page:**
> * I can view the ten most recently posted tracks.
> * So that I can read and interact with other users’ tracks.
> * I can view the track title and artist
> * So that I can quickly see what the track is and who the artist is for that track

As a logged in user, I want to be able to view a specific track and its associated annotations and upvotes
> * The tracks should be organized in a list. Each track should show track title, artist and album cover.
>

As a logged in user, I want to be able to view a specific track and all its specific information such as lyrics, annotations, votes.
> **When I'm on the /tracks/:id page:**
> * I can view the content of the track, as well as the associated annotations and upvotes
> * I can view the content of the track, as well as the associated annotations and votes
> * So that I can interact with the tracks and add my own thoughts if I want.
> * Lyrics with annotations will be highlighted and clicking on them will render the annotation

##  Updating Tracks

As a logged in user, I want to be able to edit my tracks by clicking an Edit button associated with the track anywhere that track appears.

> **When I'm on the /tracks or /tracks/:id pages:**
> * I can click "Edit" to make permanent changes to tracks I have posted.
> * So that I can fix any errors I make in the information of a track.
> * So that I can fix any errors I make or provide new information I learn in the information of a track.

##  Deleting Tracks

As a logged in user, I want to be able to delete my questions by clicking a Delete button associated with the specific track anywhere that track appears.

As a logged in user, I want to be able to delete my tracks by clicking a Delete button associated with the specific track anywhere that track appears.

> **When I'm on the /tracks, /tracks/:id, or /users/:id/tracks pages:**
> * I can click "Delete" to permanently delete a track I have posted.
> * So that if I no longer want the track to be posted it can be removed

***

##  Creating Annotations:

>

As a logged in user, I want to be able add Annotations to tracks.

> **When I'm on a tracks page:**
> * I can write and submit an annotation.
> * So I can share what I think those lyrics mean to me.
> * I can hit a button to cancel if I've decided to not add an annotation.
> * So I don't have to be forced to reload the page.

##  Viewing Annotations:

>

As a logged in user I want to be able to view the Annotations written by other users, or myself.

> **when I'm on the /:tracksId page:**
> * I can see what parts of the lyrics have had annotations added to them.
> * I can then click on each individual one to see what other users or myself have written.
> * So I can read what other users are feeling as well.

##  Editing Annotations:

>
As a logged in user I want to be able to edit the Annotations that I have left on a specific track.
> **When I'm on the /:tracksId page, and have my annotation selected:**
> * I can edit any of the information I previously left.
> * So in case I change my mind on how I feel about what I wrote.

##  Deleting Annotations:

>
As a logged in user I want to be able to delete any annotation I have previously written.

> **When I'm on the /:tracksId page, and have my annotation selected:**
> * I can delete any of the annotations I have previously left.
> * So I can not have it be viewed anymore if I no longer agree with it.
***

###  Voting System

##  Create

>
As a logged in user, I want to be able to upvote any comment or annotation, including my own comments or annotations.
> * I want to only be able to upvote any comment or annotation once, through clicking an upvote icon.
> * So that I may share my agreement or praise for other's opinions/interpretations.

As a logged in user, I want to be able to downvote any comment or annotation, including my own comments or annotations.
> * I want to only be able to downvote any comment or annotation once, through clicking a downvote icon.
> * So that I may share my state of disagreement or dislike with other's opinions/interpretations.

##  View

>
As a logged in user, I want to be able to view the upvote-to-downvote ratio on any comment or annotation.
> * If I have upvoted or downvoted a comment or annotation, I should be able to see that I have upvoted or downvoted a comment or annotation through unique color elements on the upvote/downvote.

> * So that I can see if I have already indicated my state of agreeance.

##  Delete

>

As a logged in user, I want to be able to remove my upvotes or downvotes.

> * I will be able to click the upvote or downvote to remove a vote.
> * So that I can reflect my change of mind easily.

##  Update

>

As a logged in user, I want to be able to change my upvote to a downvote, or vice versa.

> * I will be able to click the upvote button to switch my downvote to an upvote, and vice versa.
> * So that I can reflect my change of mind easily.

***

##  Viewing Comments:

>

As a logged in user, I want to be able to see the other comments listed by myself and other users.

> **When I'm on the /:tracksId page:**
> * I can see the annotation comments appear when an lyric annotation is clicked on.
> * I can see the comments about the track at the bottom of the page
> * So I know what others think about my comments or the track

##  Creating Comments:

>

As a logged in user, I want to be able to comment on the tracks lyrics and the track overall. I also want to be able to comment on the annotations of myself and others to the right of the highlighted lyric.

> **When I'm on the /:tracksId page:**
> * I want to be able to click a cancel button to make the field disappear if I decide not to comment
> * Once I comment, I want it to list my user_name at the top
> * So others know that it was myself that commented
> * Once I comment, I want another commenting box to appear below it to allow another comment.

##  Updating Comments:

>

As a logged in user I want to be able to edit my comments.

> **When I'm on the /:tracksId page:**
> * I can only see an update button on the comments that I have made
> * So that I am unable to change others comments
> * I want to be able to cancel my edit before I submit it

##  Deleting Comments:

>

As a logged in user I want to be able to delete my comments.

> **When I'm on the /:tracksId page:**
> * I can only see a delete button on the comments that I have made
> * So that I am unable to change others comments
> * I want to be able to cancel my delete before I submit it
