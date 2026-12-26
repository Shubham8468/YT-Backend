# Chain Backend

Chain Backend is a RESTful video and social media API built with Node.js, Express, MongoDB, Mongoose, JWT, Multer, and Cloudinary. It provides user authentication, profile management, video publishing, comments, likes, playlists, channel profiles, and watch history.

The project is implemented as an ES module application and exposes versioned API routes under `/api/v1`.

## Technology Stack

- Node.js
- Express 5
- MongoDB
- Mongoose 9
- JSON Web Tokens
- bcrypt
- Cookie Parser
- CORS
- Multer
- Cloudinary
- dotenv
- Nodemon

## Core Features

- User registration and login
- Access and refresh token authentication
- Secure logout and token refresh
- Password changes
- Profile details, avatar, and cover-image updates
- Channel profile aggregation with subscriber counts
- User watch history
- Video upload, retrieval, update, deletion, and publishing
- Public video feed
- Comments on videos
- Video and comment likes
- User-created playlists
- Temporary local file handling before Cloudinary uploads

## Project Structure

```text
chain_Backend/
|-- public/
|   |-- lerningDoc/       Documentation assets
|   `-- temp/             Temporary Multer uploads
|-- postman/              Postman collection and environment assets
|-- src/
|   |-- app.js            Express application and route registration
|   |-- index.js          Environment loading and server startup
|   |-- constants.js      Database name
|   |-- db/
|   |   `-- index.js      MongoDB connection
|   |-- controllers/      HTTP request and business logic
|   |-- middlewares/      JWT verification and file uploads
|   |-- models/           Mongoose schemas
|   |-- routes/           Express route definitions
|   `-- utils/            Cloudinary, API response, and error helpers
|-- package.json
`-- .env                  Local environment configuration
```

## Prerequisites

Before running the project, install:

- Node.js 18 or later
- npm
- MongoDB, either locally or through MongoDB Atlas
- A Cloudinary account

## Installation

1. Clone the repository.

```bash
git clone https://github.com/Shubham8468/my-backend-journey.git
cd my-backend-journey
```

2. Install dependencies.

```bash
npm install
```

3. Create a `.env` file in the project root.

```env
PORT=4800
MONGODB_URI=mongodb://localhost:27017
CORS_ORIGIN=http://localhost:3000

ACCESS_TOKEN_SECRET=replace_with_a_long_random_secret
ACCESS_TOKEN_EXPIRY=1d
REFRESH_TOKEN_SECRET=replace_with_a_different_long_random_secret
REFRESH_TOKEN_EXPIRY=10d

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

4. Start the development server.

```bash
npm run dev
```

The server uses `PORT` from the environment and defaults to port `8000`. The application will only start listening after a successful MongoDB connection.

## Environment Variables

| Variable | Required | Description |
| --- | --- | --- |
| `PORT` | No | HTTP server port. Defaults to `8000`. |
| `MONGODB_URI` | Yes | MongoDB connection URI without the database name. |
| `CORS_ORIGIN` | Yes | Primary frontend origin permitted by the application. |
| `ACCESS_TOKEN_SECRET` | Yes | Secret used to sign short-lived access tokens. |
| `ACCESS_TOKEN_EXPIRY` | Yes | Access token lifetime, for example `1d`. |
| `REFRESH_TOKEN_SECRET` | Yes | Secret used to sign refresh tokens. |
| `REFRESH_TOKEN_EXPIRY` | Yes | Refresh token lifetime, for example `10d`. |
| `CLOUDINARY_CLOUD_NAME` | Yes | Cloudinary account cloud name. |
| `CLOUDINARY_API_KEY` | Yes | Cloudinary API key. |
| `CLOUDINARY_API_KEY` | Yes | Cloudinary API key. |
| `CLOUDINARY_API_SECRET` | Yes | Cloudinary API secret. |

The database name configured by the application is `shubhDB`. It is appended to `MONGODB_URI` during connection.

Never commit real secrets or the `.env` file. Rotate credentials immediately if they have been exposed.

## Authentication

Protected routes require a valid access token. The token can be supplied using either of these methods:

```http
Authorization: Bearer <access_token>
```

```http
Cookie: accessToken=<access_token>
```

The login response returns both `accessToken` and `refreshToken` in the JSON body and also sets them as HTTP-only, secure cookies.

When an access token expires, call `/api/v1/user/refresh-token` with a valid refresh token in the request body or the `refreshToken` cookie.

Example refresh request:

```json
{
  "refreshToken": "<refresh_token>"
}
```

## API Base URL

```text
http://localhost:<PORT>/api/v1
```

## API Response Format

Successful and failed operations use JSON responses built around the project's `ApiResponce` and `ApiError` classes.

```json
{
  "statusCode": 200,
  "data": {},
  "message": "Operation successful.",
  "success": true
}
```

An error response includes an HTTP status code, message, and `success: false`.

## User Routes

Base path: `/api/v1/user`

| Method | Endpoint | Authentication | Description |
| --- | --- | --- | --- |
| `POST` | `/register` | No | Register a user with avatar and optional cover image |
| `POST` | `/login` | No | Log in by email or username |
| `POST` | `/logout` | Yes | Remove refresh token and clear auth cookies |
| `POST` | `/refresh-token` | No | Generate a new access and refresh token pair |
| `POST` | `/change-password` | Yes | Change the current user's password |
| `GET` | `/current-user` | Yes | Fetch the authenticated user |
| `PATCH` | `/update-account` | Yes | Update username, full name, and email |
| `PATCH` | `/avatar` | Yes | Upload and update the avatar |
| `PATCH` | `/cover-image` | Yes | Upload and update the cover image |
| `GET` | `/c/:userName` | Yes | Fetch channel profile and subscription statistics |
| `GET` | `/watch-history` | Yes | Fetch the authenticated user's watch history |

Registration multipart fields:

- `avatar`: required image file
- `coverImage`: optional image file

## Video Routes

Base path: `/api/v1/video`

| Method | Endpoint | Authentication | Description |
| --- | --- | --- | --- |
| `GET` | `/feed` | No | Fetch all published videos |
| `GET` | `/v/:id` | No | Fetch a video and increment its view count |
| `POST` | `/upload` | Yes | Upload a video and thumbnail |
| `POST` | `/delete/:id` | Yes | Delete a video and its Cloudinary assets |
| `PATCH` | `/update/:id` | Yes | Update title, description, and publication status |
| `GET` | `/all-videos` | Yes | Fetch videos uploaded by the authenticated user |

Upload multipart fields:

- `videoFile`: required video file
- `thumbnail`: required thumbnail image

## Comment Routes

Base path: `/api/v1/comment`

| Method | Endpoint | Authentication | Description |
| --- | --- | --- | --- |
| `POST` | `/new-comment/:id` | Yes | Add a comment to a video |
| `POST` | `/delete/:id` | Yes | Delete a comment |
| `PATCH` | `/edit/:id` | Yes | Edit a comment |
| `GET` | `/all-comment` | Yes | Fetch comments created by the authenticated user |
| `GET` | `/on-video/:id` | Yes | Fetch comments belonging to a video |

## Like Routes

Base path: `/api/v1/like`

| Method | Endpoint | Authentication | Description |
| --- | --- | --- | --- |
| `POST` | `/on-video/:id` | Yes | Like a video |
| `DELETE` | `/dislike-video/:id` | Yes | Remove a video like |
| `GET` | `/video-like-or-not/:id` | Yes | Check whether the user liked a video |
| `GET` | `/total/:id` | Yes | Get a video's total like count |
| `POST` | `/on-comment/:id` | Yes | Like a comment |
| `DELETE` | `/dislike-comment/:id` | Yes | Remove a comment like |
| `GET` | `/comment-like-or-not/:id` | Yes | Check whether the user liked a comment |
| `GET` | `/total-comment/:id` | Yes | Get a comment's total like count |

## Playlist Routes

Base path: `/api/v1/playlist`

| Method | Endpoint | Authentication | Description |
| --- | --- | --- | --- |
| `POST` | `/create` | Yes | Create a playlist |
| `PATCH` | `/:playlistId/add/:vidoeId` | Yes | Add a video to a playlist |
| `GET` | `/user/:playlistId` | Yes | Fetch an owned playlist and its videos |
| `PATCH` | `/:playlistId/remove/:videoId` | Yes | Remove a video from a playlist |
| `GET` | `/all` | Yes | Fetch playlists created by the authenticated user |
| `PATCH` | `/update/:playlistId` | Yes | Update playlist name and description |
| `DELETE` | `/delete/:playlistId` | Yes | Delete a playlist |

## Data Models

### User

- `userName`
- `email`
- `fullName`
- `avatar`
- `coverImage`
- `watchHistory`
- `password`
- `refreshToken`
- Creation and update timestamps

Passwords are hashed with bcrypt before saving. Access and refresh tokens are generated with JWT and include configured expiration periods.

### Video

- `videoFile` public ID and URL
- `thumbnail` public ID and URL
- `title`
- `description`
- `duration`
- `vives` view count
- `isPublished`
- `owner`
- Creation and update timestamps

The video model is prepared for Mongoose aggregate pagination.

### Comment

- `content`
- `video`
- `owner`
- Creation and update timestamps

### Like

- `video`
- `comment`
- `tweet`
- `likeBy`
- Creation and update timestamps

The like schema supports videos and comments. Tweet support is present in the data model, but no tweet controller or route is currently registered.

### Playlist

- `name`
- `discription`
- `videos`
- `owner`
- Creation and update timestamps

### Subscription

- `subscriber`
- `channel`
- Creation and update timestamps

### Tweet

- `content`
- `owner`
- Creation and update timestamps

## File Upload Behavior

Multer stores incoming files temporarily in `public/temp`. Cloudinary uploads use `resource_type: "auto"`, which allows image and video resources to be processed.

After a successful Cloudinary upload or an upload failure, the temporary local file is removed. For video deletion, the controller attempts to delete both the video and thumbnail using their Cloudinary public IDs.

## Postman Collection

API request assets are included in the `postman/` directory. Import the collection and workspace environment files into Postman if they are used for local API testing.

The collection is organized across:

- User registration and authentication
- User and video resources
- Comments
- Likes
- Playlists
- Postman environments and workspace globals

## Development Commands

```bash
npm run dev
```

The `dev` script runs `src/index.js` with Nodemon and restarts the server when source files change.

Prettier and Nodemon are included as development dependencies.

## Operational Notes

- MongoDB connection failures stop the process with a non-zero exit code.
- JSON and URL-encoded request bodies are limited to 16 KB.
- Static files are served from `public/`.
- Local uploads are stored under `public/temp/`.
- Auth cookies are configured with `httpOnly` and `secure`.
- The public feed does not include the `videoFile` field.
- Fetching a video directly increments its view count.
- Fetching a video through an authenticated client may add it to the user's watch history.
- The application has no automated test suite or test script in `package.json`.
- A global error middleware is not currently registered.
- Some route and model field names use historical spelling, including `vives`, `discription`, `vidoeId`, `Accound`, and `PlyaList`.

## Production Recommendations

Before deploying to production:

- Use HTTPS and set cookies appropriately for the deployment domain.
- Set strong, unique access and refresh token secrets.
- Restrict CORS to an explicit allowlist.
- Add centralized request validation and error handling.
- Add route-level ownership checks before update and delete operations.
- Add unique constraints or indexes where duplicate actions must be prevented.
- Add automated unit and integration tests.
- Configure request logging and production monitoring.
- Store uploads and temporary files in persistent or ephemeral infrastructure with appropriate cleanup.
- Use environment-specific Cloudinary configuration.
- Add pagination for video, comment, playlist, and watch-history lists.