In progress.
# **Database Schema and Backend Routes**
## **Database Schema**

![SoundUp](https://github.com/TheZayWay/SoundUp/assets/121142977/3afa22e5-4d1f-4e48-820a-d21444c2a4db)

## **Backend Routes**
## API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## User

* A user may create, sign in and sign out of an account.
  
  * `POST /api/auth/login`
  * `GET /api/auth/logout`
  * `POST /api/auth/signup`

## Songs

* A logged in user may upload, play, pause, stop or delete their song.
  
  * `GET /api/songs/play/<filename>`
  * `POST /api/songs/upload`
  * `PUT /api/songs/:songsId/update`
  * `DELETE /api/songs/:songsId/delete`
  


