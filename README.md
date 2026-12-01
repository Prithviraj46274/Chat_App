# QuickChat

QuickChat is a real-time chat application with account registration and login, user profiles, online presence, and one-to-one messaging. It uses React and Vite for the client, Express and Socket.IO for the API and real-time events, MongoDB for persistence, and Cloudinary for image uploads.

## Run with Docker Compose

### Requirements

- Docker with the Compose plugin
- A Cloudinary account if you want profile-photo and chat-image uploads

### Start

1. Copy `.env.example` to `.env` in the repository root.
2. Set `JWT_SECRET` in `.env` to a long, unique random value. Leave the Cloudinary values blank if you do not need image uploads.
3. Build and start the application:

   ```sh
   docker compose up --build
   ```

4. Open [http://localhost:8080](http://localhost:8080).

The client is served on port `8080`, the API and Socket.IO server on port `5000`, and MongoDB data is stored in the `mongo-data` Docker volume.

To stop the containers, run:

```sh
docker compose down
```

### Configuration

| Variable | Required | Description |
| --- | --- | --- |
| `JWT_SECRET` | Yes | Secret used to sign authentication tokens. Set a unique value before starting. |
| `CLOUDINARY_CLOUD_NAME` | For uploads | Cloudinary cloud name. |
| `CLOUDINARY_API_KEY` | For uploads | Cloudinary API key. |
| `CLOUDINARY_API_SECRET` | For uploads | Cloudinary API secret. |
| `VITE_BACKEND_URL` | No | Backend URL embedded into the client at build time. Defaults to `http://localhost:5000` for local Compose use. |

For a remote deployment, set `VITE_BACKEND_URL` to the backend address reachable from the users' browsers, then rebuild the client. Do not commit `.env` or credentials.

## Local development

The client and server can also be run separately. Start a MongoDB instance, then configure the server environment with:

- `MONGODB_URI` — MongoDB connection URI; the server appends `/chat-app` as its database name.
- `JWT_SECRET` — token signing secret.
- `PORT` — optional server port; defaults to `5000`.
- `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, and `CLOUDINARY_API_SECRET` — required for image uploads.

In `Client`, set `VITE_BACKEND_URL` to the server URL, install dependencies, and run `npm run dev`. In `server`, install dependencies and run `npm start` (or `npm run server` for the nodemon development server).

## Project structure

```text
Client/   React + Vite web client
server/   Express, Socket.IO, and MongoDB API
```
