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
  * `GET /api/songs/play/<filename>`
  * `GET /api/songs/:songId`
  * `DELETE /api/songs/:songId/delete`
  
* A logged in user may update a songs information. 
  
  * `PUT /api/songs/:songId/update`


