In progress.
# **Database Schema and Backend Routes**
## **Database Schema**

![SoundUp](https://github.com/TheZayWay/SoundUp/assets/121142977/79e34de0-faed-4c33-8be3-4372fab3fcd0)

## **Backend Routes**

## Users

* A user may create, log in and log out of an account.
  
  * `POST /api/auth/signup`
  * `POST /api/auth/login`
  * `GET /api/auth/logout`
  

## Songs

* A logged in user may upload, play, pause, stop or delete their song.
 
  * `POST /api/songs/upload`
  * `GET /api/songs/play/uploads/path:<filename>`
  * `GET /api/songs/:songId`
  * `DELETE /api/songs/<int:id>/delete`
  
* A logged in user may update a songs information. 
  
  * `PUT /api/songs/<int:id>/update`

* Allows the user to view either all songs or a specified number of songs."
  
  * `GET /api/songs/`
  * `GET /api/songs/title`
  * `GET /api/songs/uploadedat`
  * `GET /api/songs/<int:id>`
  * `GET /api/songs/current`
  




