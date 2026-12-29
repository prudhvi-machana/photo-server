# Building a Private Family Photo Server: My Engineering Journey

> A first-person account of why I started this project, how I built it, the problems I ran into, the decisions I made, and what I still want to improve.

## Why I started building this

I wanted a place where my family could keep its photos and videos without depending entirely on third-party cloud storage. The idea was not just to build another gallery app. I wanted to understand what happens behind a service like a personal cloud: how a phone uploads a file, how a server identifies its owner, where the original file lives, how the application retrieves it, and how all of those pieces work together.

I also wanted to make use of an old HP 530 notebook that I already had. Instead of treating it as an obsolete laptop, I wanted to turn it into a small home server. That gave the project a real constraint from the beginning: the server had to work with limited hardware, rather than assuming that I had a modern machine with plenty of RAM and processing power.

The project gradually became two applications working together:

- **photo-server** is the backend. It receives requests, authenticates users, stores media and metadata, and exposes APIs.
- **photo-app** is the Flutter Android application. It gives users an interface to sign in, browse their media, upload files, and work with albums.

I approached the project as a learning exercise as much as a product. This was my first mobile application, so I was learning not only how to connect an app to a backend, but also how Flutter organises an application into widgets, screens, services, and state.

## Turning an old laptop into a server

The first major decision was to use the hardware I already owned. The server machine was an old HP 530 notebook with an Intel Core Duo T2400 processor, 2 GB of RAM, and a 320 GB internal hard drive. I installed antiX Linux on it because I needed a lightweight operating system that could run on the machine without consuming resources unnecessarily.

This was a deliberate trade-off. A newer machine or a dedicated NAS would offer more performance and a more convenient setup, but it would also mean additional cost. For the first version, I preferred to reuse existing hardware and accept its limitations.

The laptop became the storage and backend host. The media files live on its internal disk, while the backend runs as a service that the Android application can reach over the local network. I used FastAPI's development server through Uvicorn, binding it to all network interfaces so that another device on the same network could reach it.

During development, I used the server's IP address and port to access the API and its interactive documentation. The health endpoint became a simple way to distinguish a running backend from a network or application problem.

One lesson from this setup was that a server's address is not necessarily permanent. The laptop received different local IP addresses as the network changed. I also experimented with accessing it through an mDNS hostname such as `homelab.local`. That was convenient when name resolution worked, but it stopped resolving reliably after I moved between networks. The practical lesson was that a hostname is only useful when the network supports resolving it consistently. For development, I kept the server address configurable rather than treating one IP address as permanent.

This also exposed an important boundary in the first version: being reachable on the same Wi-Fi network is not the same as being securely reachable from anywhere on the internet. Remote access, stable addressing, and secure exposure need their own design and should not be assumed to exist just because the API works on a LAN.

## Choosing the backend

I chose Python with FastAPI for the backend. FastAPI made it straightforward to define HTTP endpoints, validate request data, organise routes, and inspect the API through automatically generated OpenAPI documentation. It also let me keep the backend understandable while I was learning how the different layers fit together.

The backend uses SQLAlchemy to communicate with SQLite. SQLite was a sensible starting point for a single-machine deployment: it does not require a separate database server, and the database is stored as a local file. That reduced operational complexity on a machine with only 2 GB of RAM.

The trade-off is that SQLite is not a drop-in answer for every scale or concurrency requirement. If the number of users, simultaneous writes, or operational requirements grow substantially, I may need to revisit the database choice. For a small family server, the simplicity was more valuable than introducing a separate database service at the beginning.

The code is organised around separate responsibilities. The application entry point registers routers; authentication code handles identity and tokens; database models describe persistent records; API modules implement media and album operations; and storage utilities deal with filesystem paths and filenames. This separation makes it easier to locate a feature without placing the entire application in one large file.

## Building authentication before private media

A family storage service needs to know which user owns each file. I therefore treated authentication and ownership as foundational rather than as features to add after the gallery was complete.

The backend provides registration, login, token refresh, and a current-user endpoint. Passwords are hashed with Argon2 rather than stored as plain text. After a successful login, the server issues JWT access and refresh tokens. Protected endpoints use a dependency to identify the current user from the bearer token.

This gives the application a consistent way to answer an important question: whose data is being requested? Media queries are scoped to the authenticated user's ID, so a user should only be able to list or retrieve records belonging to that account.

The app also needs to preserve a session between launches. The Flutter side has an authentication service and token-storage layer. At startup, it retrieves the saved access token and asks the backend to validate the session. If the session is valid, the user proceeds to the home screen; otherwise, the app returns to login. The app also has a refresh-token flow so an expired access token does not automatically mean that the user must sign in again.

This design is more involved than sending a username and password with every request, but it avoids repeatedly transmitting credentials and gives the backend a clear authentication boundary. Token expiry, refresh behaviour, secure token storage, logout, and revocation still deserve careful security review as the project matures.

## Designing the database and file storage together

A media file and its database record are related, but they are not the same thing. The actual photo or video is stored on disk. The database stores information that helps the application find and describe it: its owner, filename, original filename, MIME type, size, upload time, and other metadata.

This separation matters because storing large binary files directly inside a relational database would make the database responsible for both metadata queries and bulk media storage. I chose filesystem storage for the media and SQLite for the records.

The storage layer creates user-specific directories. This keeps one user's files separated from another user's files at the filesystem level as well as at the API-query level. Generated storage filenames also avoid relying on the original uploaded filename as a unique path.

I also enabled SQLite foreign-key enforcement on database connections. This is important because defining relationships in application code is not enough if the database itself is not enforcing the constraints.

Database schema changes need to be handled deliberately as the application evolves. Alembic is included in the backend dependencies for schema migration work. One implementation detail worth revisiting is that the current application entry point also calls SQLAlchemy's `Base.metadata.create_all()` at import time. That is convenient for creating missing tables in an early prototype, but it is not a substitute for a disciplined migration workflow. The long-term direction should be to make Alembic revisions the authoritative way to evolve an existing database, and to avoid relying on startup table creation as the production schema-management strategy.

## Uploading media without exhausting the server

One of the most important constraints came from the server's 2 GB of RAM. A naive upload implementation could read an entire large video into memory before writing it to disk. That would make memory usage grow with the size of the upload and could cause the server to become unstable.

I therefore implemented uploads as chunks. The current backend reads upload data in 1 MB pieces and writes each piece to the destination file before reading the next one. It also enforces a maximum upload size of 1 GB.

The key trade-off is straightforward: a little more file-handling logic in exchange for bounded application memory usage. The file still occupies disk space, but the backend does not need to hold the entire file in RAM.

I also treated partial uploads as a failure case that needed cleanup. If an upload exceeds the size limit or an exception occurs while writing it, the incomplete file is removed. When saving a video and its playback copy, the backend attempts to roll back the database transaction and remove both files if the operation fails. This matters because filesystem writes and database transactions are separate systems; a database rollback cannot automatically undo a file that has already been written.

A future improvement is to make upload state more explicit and recoverable. If the machine loses power between writing a file and committing its database record, or vice versa, the two can become inconsistent. A durable upload-state model and a startup reconciliation process would help identify incomplete uploads and orphaned files instead of relying only on request-time cleanup.

## Handling photos and thumbnails

The gallery should not need to download every full-resolution original just to display a grid of small previews. That would waste bandwidth, storage I/O, and time, especially when the server is an old laptop and the client is a phone.

I added thumbnail generation on the backend. Pillow is used to resize image files into smaller JPEG previews. For videos, FFmpeg is used to extract a frame and scale it down. The thumbnail is stored separately and reused when it already exists, so the same preview does not need to be generated on every request.

This is a practical example of moving work to the server in order to make browsing lighter for the client. It does introduce extra disk usage and processing work, and video thumbnail generation depends on FFmpeg being installed and available. The implementation also needs robust handling for unsupported, corrupted, or unusually large media files.

## Making videos practical on limited hardware

Videos are more demanding than photos. Serving a large original video directly can be slow to start, difficult for some clients to play smoothly, and expensive in bandwidth. Transcoding every video on the old server would also consume CPU and memory that the machine does not have much of.

I chose a compromise: keep the original video and create a separate playback copy. The current app-side API service invokes a native Android method-channel operation to create a playback video before uploading. The client then sends both the original and the playback copy to the backend. The backend stores the original in the user's media directory and the playback copy under a variants directory, and records the variant in the database.

The backend currently identifies the playback variant as `1080p`. The photo API exposes playback status and a playback URL, and the playback endpoint supports HTTP range responses so a video player can request portions of a file instead of always downloading the entire video from the beginning.

This is a deliberate distribution of work. The phone performs the conversion, while the server stores and serves the resulting files. It avoids making the low-powered server responsible for all transcoding. The cost is that the client has more work to do before upload, the upload sends two files instead of one, and the app must manage temporary playback files. It also means that the client-side transcoding implementation and supported Android devices need testing.

The backend currently expects the original and playback file as part of the same upload operation. A more resilient design would track processing and upload states explicitly, validate that the playback copy is actually usable, and recover cleanly if a device or network disconnects halfway through the process.

## Adding the features that make it a family gallery

Once the basic media pipeline existed, I started adding the behaviours expected from a usable gallery rather than stopping at a file-upload demo.

The backend has endpoints for listing a user's photos, retrieving recent photos, retrieving favourites, marking and unmarking favourites, and accessing media thumbnails and originals. It also has album endpoints for creating and managing albums and associating photos with them.

The app is organised into screens and services rather than putting every network request directly inside the widgets. The home screen switches between the Photos and Albums sections. The API service translates HTTP responses into app models such as photos and albums, while the screen widgets are responsible for presenting the data and responding to user interaction.

This separation became particularly important because I was learning Flutter while building the project. A Flutter widget is a reusable description of part of the interface. A screen is usually a larger composition of widgets representing a destination in the app. Stateful widgets are useful when a part of the interface needs to update in response to changing data or user actions. Services, by contrast, are not UI elements: they contain reusable operations such as calling the API, storing tokens, or managing transfers.

Understanding these boundaries helped me navigate the codebase by responsibility instead of trying to memorise every line.

## Trash and recovery

Deleting a photo immediately and permanently is risky in a family storage application. I implemented a trash flow in which deleted media is marked with a deletion timestamp rather than being removed immediately. The API can list trashed items and calculate how many days remain in the retention period.

The current backend uses a 30-day retention period. It runs a cleanup pass when the application starts and then schedules another pass every 24 hours. Expired records and their associated files can then be permanently removed.

This is a usability-versus-storage trade-off. Keeping deleted files for a period gives users a chance to recover from accidental deletion, but it means that the server must retain that disk space until the retention period ends. The cleanup process also needs to be reliable and should be monitored so failures do not silently leave old data behind.

## The Flutter application

I built the Android client using Flutter and Dart. The app's entry point initialises Flutter, initialises the transfer manager, and starts the application. A startup screen checks whether a saved session is still valid before routing the user to login or the home screen.

The app uses separate screens for major destinations and services for backend communication and authentication. The API service handles operations such as fetching photos, fetching albums, uploading media, downloading media, changing favourites, and moving photos into albums. Data models represent the objects returned by the backend.

The dependencies in the current Flutter project include the HTTP client, shared preferences, image picker, path provider, video player, background downloader, and photo-library packages. These reflect the features the app is being built around: talking to the server, selecting local media, handling files, playing videos, and supporting transfers.

For background uploads, the transfer manager stages selected files in application support storage and passes the staged file paths, authentication information, server URL, and optional album ID to a native method channel. Staging is important because a selected file may not remain available at its original location throughout a long-running background operation. The native background-transfer implementation and its behaviour across process termination, device restart, token expiry, and network changes should be treated as an area requiring continued validation rather than assumed to be complete merely because the Dart interface exists.

## Problems that changed how I approached the project

Not every problem was a single bug with a neat fix. Some problems exposed assumptions in the original design.

**The server's IP address changed.** I initially relied on a local IP address to connect the phone to the laptop. When the network changed, that address was no longer valid. I tested local hostname resolution, but it was not reliable across all networks. I learned to keep the base URL configurable and to distinguish application errors from basic network reachability problems.

**The server had very limited memory.** Uploading and processing large media files could not be designed as though the server had abundant RAM. Chunked file writes and client-side video conversion were ways to keep the server's workload manageable.

**Video playback needed more than a download endpoint.** A player may request a specific byte range, so the backend needed to support range-based responses. Keeping a playback copy separate from the original also let the system optimise playback without discarding the source file.

**The database and filesystem could get out of sync.** A database transaction cannot roll back a file write. I added cleanup around failed upload operations, and identified persistent upload state and startup reconciliation as necessary next steps for stronger crash recovery.

**The mobile app was a new domain for me.** I initially needed to understand what widgets, screens, state, navigation, and services meant before I could confidently navigate the Flutter code. I shifted from trying to read code line by line to understanding the structure first: where the UI lives, where API calls live, where authentication is handled, and how data moves between them.

**Gallery date navigation needed careful handling.** The gallery's date-based navigation and the relationship between a date jump and the displayed media position became an issue worth isolating rather than treating as a cosmetic UI detail. The anchoring/date-jump behaviour still needs to be verified end-to-end against the actual gallery dataset and scroll position. It should not be considered finished until the selected date consistently lands on the intended group of media.

These problems taught me to look beyond the visible symptom. A failed image load might be a URL configuration issue, an authentication issue, a missing file, or a thumbnail-generation failure. A video that does not play might be a missing playback variant, an incorrect range response, or a client-side player issue. Debugging became a process of tracing a request across the app, network, API, database, and filesystem.

## The architecture today

At a high level, the current flow looks like this:

1. The user opens the Flutter app.
2. The app restores and validates the saved session, or asks the user to log in.
3. The app sends authenticated HTTP requests to the FastAPI backend.
4. FastAPI identifies the current user and uses SQLAlchemy to query that user's records in SQLite.
5. For media operations, the backend reads from or writes to the user's storage directories.
6. The app receives metadata and media URLs, then loads thumbnails, originals, or playback copies as needed.

The important separation is that the database describes the media, the filesystem holds the actual media, the backend enforces access and coordinates operations, and the Flutter app provides the user experience.

## Trade-offs I intentionally accepted

The project is not built around the assumption that every component must be the most scalable option available. I chose options that were understandable, inexpensive, and practical for the hardware I had.

| Decision | Why I chose it | Cost or limitation |
|---|---|---|
| Reuse the old laptop | No additional server hardware cost | Limited CPU, RAM, and reliability |
| antiX Linux | Lightweight on old hardware | Less familiar than mainstream desktop/server distributions |
| FastAPI | Clear API structure and automatic documentation | Python application still needs careful resource management |
| SQLite | Simple local database with no separate DB service | Less suitable for heavier concurrent-write workloads |
| Filesystem media storage | Keeps large binaries out of the database | Requires explicit file/database consistency handling |
| 1 MB upload chunks | Bounds upload memory usage | More file-handling logic and request duration |
| 1 GB upload limit | Prevents unbounded individual uploads | Larger files need a future resumable-upload design |
| Client-side video conversion | Avoids heavy transcoding on the old server | More work and temporary storage on the phone |
| Separate playback variant | Optimises playback while preserving the original | Extra disk usage and upload bandwidth |
| LAN-first access | Simple and safer initial deployment boundary | Does not provide secure access from arbitrary networks |

These are not permanent truths. They are decisions made for the current constraints. If the hardware, number of users, or usage pattern changes, some of them should be revisited.

## What is built and what still needs work

The repository already contains a meaningful working foundation: authentication routes, user-scoped media APIs, photo and video upload handling, thumbnails, video playback variants, favourites, trash handling, album APIs, and a Flutter client with authentication, photo and album screens, media selection, and transfer-related services.

However, a code path existing in a repository does not automatically prove that the complete feature is production-ready on every device and network. The remaining work is as much about reliability, testing, and operational safety as it is about adding screens.

### Remaining work and priorities

1. **Make uploads recoverable.** Persist upload states, handle interrupted transfers, and reconcile database records with files after a crash or restart.
2. **Finish and validate background transfers.** Test large batches, app termination, network loss, token refresh, retries, duplicate prevention, and cleanup of staged files.
3. **Verify gallery date navigation.** Fix and test date-jump anchoring with real media sets, including dates with many items and dates with no items.
4. **Strengthen database migrations.** Establish Alembic as the authoritative schema migration process and remove ambiguity between migrations and startup table creation.
5. **Improve security.** Review token storage on Android, token expiry and revocation, password policies, secret management, request validation, and protection against unintended public exposure.
6. **Improve backup and restore.** A media server is only useful if the files and database can be recovered after disk failure. Define a backup process and test restoration.
7. **Improve observability.** Replace ad-hoc prints with structured logs and make failures in uploads, thumbnail generation, cleanup, and background jobs easier to diagnose.
8. **Test on real network conditions.** Validate behaviour when the server IP changes, Wi-Fi disconnects, the app is backgrounded, and the server restarts.
9. **Review performance on the actual hardware.** Measure memory, CPU, disk usage, thumbnail generation time, and video playback rather than assuming the design is efficient.
10. **Complete the family-sharing experience.** Validate account isolation and define the intended permissions for private libraries and shared albums before expanding sharing behaviour.
11. **Plan secure remote access.** If access outside the home network is needed, design it explicitly with secure transport, authentication, and a stable access method. Do not expose the development server directly to the public internet.
12. **Improve the user experience.** Continue refining loading states, empty states, error messages, media browsing, and the Android TV or larger-screen experience if that remains part of the product goal.

## What this project has taught me

The biggest outcome is not simply that I now have a backend and an Android application. I have had to think about the complete lifecycle of data: selecting a file on a phone, transferring it over a network, authenticating the request, validating the user, writing the file to disk, recording metadata, generating previews, and retrieving the media later.

I also learned that engineering is often the process of choosing which constraint to accept. I could have used a more powerful server, a more complex database, or server-side video transcoding. Instead, I chose a lightweight operating system, a local database, chunked uploads, filesystem storage, and client-side video conversion because those decisions matched the machine I had.

There is still a lot to improve, especially around reliability, recovery, security, backups, and testing. But the project has moved beyond a simple upload experiment. It is a real client-server application with authentication, persistent metadata, media storage, and a growing set of gallery features. My next goal is to make the existing system dependable before adding complexity.

---

## Repository map

The two repositories form one product:

- **Backend:** [prudhvi-machana/photo-server](https://github.com/prudhvi-machana/photo-server)
- **Android app:** [prudhvi-machana/photo-app](https://github.com/prudhvi-machana/photo-app)

The backend's main entry point is `app/main.py`. Authentication is organised under `app/auth/`, database setup and models under `app/db/`, media endpoints under `app/api/`, and filesystem operations under `app/storage/`.

The Flutter entry point is `lib/main.dart`. Major UI destinations are under `lib/screens/`, API and authentication operations are under `lib/services/`, and data representations are under `lib/models/`.
