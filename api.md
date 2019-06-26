# GET *
wild card. any unused api will be routed to index page for react-route to handle. if no page is found, return not found page.

http://localhost:8080/

# GET	/
welcome page

http://localhost:8080/

# GET	/detail/:id
video detail page

http://localhost:8080/detail/1

# GET	/browse
browse page

http://localhost:8080/browse

# GET	/video/:id
video page that contains an embedded video

http://localhost:8080/video/1

# GET	/upload
upload page for video

http://localhost:8080/upload

# GET	/signup
signup page

http://localhost:8080/signup

# GET	/signin
signin page

http://localhost:8080/signin

# GET	/group
group page

http://localhost:8080/group

# GET	/groupadd
join or create group age

http://localhost:8080/groupadd

# GET	/history
history page

http://localhost:8080/history

# GET	/my_video
user video page

http://localhost:8080/my_video

# GET	/group/:id
group detail page

http://localhost:8080/group/1

# GET	/group/invite/:id
admin page for managing group requests

http://localhost:8080/group/invite/1

# POST	/api/auth/signup
user sign up api

http://localhost:8080/api/auth/signup

# POST	/api/auth/signin
user sign in api

http://localhost:8080/api/auth/signin

# GET	/api/auth/signout
user sign out api

http://localhost:8080/api/auth/signout

# GET	/api/auth/currentuser
return current login user

http://localhost:8080/api/auth/currentuser

# GET	/api/comment/:videoId
get all comments on a video with video id

http://localhost:8080/api/comment/1

# POST	/api/comment/submit
submit comment form

http://localhost:8080/api/submit

# POST	/api/comment/delete
delete comment

http://localhost:8080/api/delete

# GET	/api/genre
all genres in JSON format

http://localhost:8080/api/genre/

# GET	/api/genre/:id
genre with a specific id in JSON format

http://localhost:8080/api/genre/1

# GET	/api/group
all group detail in JSON format

http://localhost:8080/api/group/

# GET	/api/yourgroup
current user's group detail in JSON format

http://localhost:8080/api/group/yourgroup

# POST	/api/group/add
create a group

http://localhost:8080/api/group/add

# POST	/api/group/leave/:id
leave or delete a group with specific id

http://localhost:8080/api/group/leave

# GET	/api/group/:id
specific group detail in JSON format

http://localhost:8080/api/group/1

# POST	/api/group/adduser/:groupid/:userid
accept specific user group request to specific group

http://localhost:8080/api/group/adduser/1/1

# POST	/api/group/decline/:groupid/:userid
remove user group request to specific group

http://localhost:8080/api/group/decline/1/1

# POST	/api/group/join/:id
join specific public group

http://localhost:8080/api/group/join/1

# POST	/api/group/request/:id
send group request to group admin

http://localhost:8080/api/group/request/1

# GET	/api/group/status/:id
status id in JSON format

http://localhost:8080/api/group/status/1

# GET	/api/group/totalusers/:id
total group users in JSON format

http://localhost:8080/api/group/totalusers/1

# GET	/api/group/groupinvites/:id
return group request of specific group in JSON format

http://localhost:8080/api/group/groupinvites/1

# GET	/api/group/groupmaster/:id
return group master of specific group in JSON format

http://localhost:8080/api/group/groupmaster/1

# GET	/api/history
all history detail in JSON format

http://localhost:8080/api/history

# GET	/api/history/user
current user history detail in JSON format

http://localhost:8080/api/history/user

# GET	/api/history/1
return specific history in JSON format

http://localhost:8080/api/history/1

# POST	/api/rating/addrating
add user rating

http://localhost:8080/api/rating/addrating

# POST	/api/rating/:videoid
return all users rating of specific video in JSON format

http://localhost:8080/api/rating/1

# POST	/api/rating/:videoid/user
current user rating on specific video

http://localhost:8080/api/rating/1/user

# POST	/api/rating/:id/updaterating
update current user rating on specific video

http://localhost:8080/api/rating/1/updaterating

# GET	/api/video
all video detail in JSON format

http://localhost:8080/api/video/

# GET	/api/video/user
current user's videos in JSON format

http://localhost:8080/api/video/user

# GET	/api/video/user/recommended
current user's recommended videos in JSON format

http://localhost:8080/api/video/user/recommended

# GET	/api/video/group/:id
all video detail of specific group in JSON format

http://localhost:8080/api/video/group/1

# POST	/api/video/upload
post video files to store them on file system and database

http://localhost:8080/api/video/upload

# GET	/api/video/:id
specific video detail in JSON format

http://localhost:8080/api/video/1

# GET	/api/video/:id/stream
pipe video file to api

http://localhost:8080/api/video/1/stream

# GET	/api/video/:id/icon
video thumbnail

http://localhost:8080/api/video/1/icon

# POST	/api/video/:id/edit
edit specific video

http://localhost:8080/api/video/1/edit

# POST	/api/video/:id/delete
delete specific video

http://localhost:8080/api/video/1/delete

# POST	/api/video/:id/count
update sepcific video view count

http://localhost:8080/api/video/1/count