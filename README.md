# 253_APIFILE — Komik, Penulis & Genre REST API

REST API built with **Node.js**, **Express**, **Sequelize (PostgreSQL)**, **JWT**, **Bcrypt**, and **Multer** for managing `Penulis` (authors), `Genre`, and `Komik` (with image upload).

---

## API Testing Screenshots

### 1. Register Penulis (`POST /api/register`)
Registers a new author with `nama`, `email`, and hashed `password` (`201 Created`).

![Register Penulis](screenshots/01-register.png)

### 2. Login (`POST /api/login`)
Authenticates the author and returns a signed JWT token (`200 OK`).

![Login](screenshots/02-login.png)

### 3. Create Genre (`POST /api/genre`)
Creates a new genre using Bearer Token authorization (`201 Created`).

![Create Genre](screenshots/03-create-genre.png)

### 4. Get All Genres (`GET /api/genre`)
Retrieves all genres from the database (`200 OK`).

![Get All Genres](screenshots/04-get-genre.png)

### 5. Update Genre (`PUT /api/genre/:id`)
Updates an existing genre's `nama` and `deskripsi` (`200 OK`).

![Update Genre](screenshots/05-update-genre.png)

### 6. Delete Genre (`DELETE /api/genre/:id`)
Deletes a genre by ID (`200 OK`).

![Delete Genre](screenshots/06-delete-genre.png)

### 7. Create Komik — JSON (`POST /api/komik`)
Creates a new comic with `judul`, `sinopsis`, `tahun_terbit`, `penulis_id`, and `genre_ids` (`201 Created`).

![Create Komik JSON](screenshots/07-create-komik-json.png)

### 8. Create Komik — Image Upload (`POST /api/komik`)
Creates a new comic using `form-data` with a `gambar` image file uploaded via Multer to `uploads/` (`201 Created`).

![Create Komik Upload](screenshots/08-create-komik-upload.png)

### 9. Get All Komik (`GET /api/komik`)
Retrieves all comics along with their associated `penulis` and `genre` records (`200 OK`).

![Get All Komik](screenshots/09-get-komik.png)

### 10. Update Komik (`PUT /api/komik/:id`)
Updates a comic's details and genre associations (`200 OK`).

![Update Komik](screenshots/10-update-komik.png)

### 11. Delete Komik (`DELETE /api/komik/:id`)
Deletes a comic by ID (`200 OK`).

![Delete Komik](screenshots/11-delete-komik.png)
