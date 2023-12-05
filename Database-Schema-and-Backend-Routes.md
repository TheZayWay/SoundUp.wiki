In progress.
# **Database Schema and Backend Routes**
## **Database Schema**

![SoundUp](https://github.com/TheZayWay/SoundUp/assets/121142977/dec9c7c7-7c3a-4872-9e17-f68eea0ed55e)


## **Backend Routes**
## API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## User

* A user may create, log in and log out of an account.
  
  * `POST /api/auth/signup`
  * `POST /api/auth/login`
  * `GET /api/auth/logout`
  

## Songs

* A logged in user may upload, play, pause, stop or delete their song.
 
  * `POST /api/songs/upload`
  * `GET /api/songs/play/<filename>` 
  * `DELETE /api/songs/:songsId/delete`
  
* A logged in user may update a songs information. 
  
  * `PUT /api/songs/:songsId/update`


