# Backend Routes

## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
- `GET /api/users/:id` - show user info when on their page (uploaded videos, liked videos, etc)
- `POST /api/users` - create a new user (sign up)
### `sessions`
- `POST /api/session` - log in a user
- `DELETE /api/session` - log out a user
### `videos`
- `POST /api/videos` - upload a new video
- `GET /api/videos/:id` - show single specific video
- `DELETE /api/videos/:id` - delete specific video
- `GET /api/videos` - show all videos under some search conditions
### `comments`
- `DELETE /api/videos/:id/comments/:id` - delete specific comment
- `POST /api/videos/:id/comments` - create new comment on the video with current user 
### `likes`
- `POST /api/videos/:id/likes` - like a video
- `DELETE /api/videos/:id/likes` - unlike a video