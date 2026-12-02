# Gemini Flash API Project

## Introduction

This project is a Node.js Express server designed to interact with the Google Gemini AI. It provides a set of API endpoints for generating content from text, images, documents, and audio.

This documentation outlines the project structure, application flow, and how to use the API.

## Project Structure

The project has been refactored to follow a more organized and scalable structure, separating concerns into different directories.

```
gemini-flash-api/
├── src/
│   ├── config/
│   │   └── index.js      # Configuration (API keys, ports)
│   ├── controllers/
│   │   └── generateController.js  # Request/response logic
│   ├── middlewares/
│   │   └── apiKey.js       # x-api-key authentication middleware
│   ├── routes/
│   │   └── generate.js     # API route definitions
│   ├── services/
│   │   └── geminiService.js # Gemini AI interaction logic
│   └── app.js            # Main Express application setup
├── public/
│   └── index.html        # Public homepage (Tailwind CSS)
├── .env                  # Environment variables (API key)
├── index.js              # Application entry point
├── package.json
└── README.md             # This documentation
```

### Directory Roles

*   **`src/`**: Contains all the application's source code.
*   **`src/config/`**: Manages configuration. `index.js` loads environment variables from the `.env` file, such as the Gemini API key and server port.
*   **`src/services/`**: Holds the core business logic. `geminiService.js` encapsulates all the functions that directly interact with the Google Gemini API.
*   **`src/controllers/`**: Acts as the bridge between the routes and the services. `generateController.js` contains the functions that handle incoming HTTP requests, call the appropriate service, and then formulate and send the HTTP response.
*   **`src/middlewares/`**: Holds request middleware. `apiKey.js` verifies the `x-api-key` header before a request reaches any endpoint.
*   **`src/routes/`**: Defines the API's endpoints. `generate.js` maps the URL paths (e.g., `/generate-text`) to the corresponding controller functions.
*   **`src/app.js`**: The heart of the application. It initializes the Express server, serves the public homepage from `public/`, sets up middleware (like `express.json()` and API key auth), and connects the defined routes.
*   **`index.js`**: The main entry point for starting the application. It simply imports and runs `src/app.js`.

## Application Flow

Here’s how a typical request is handled, using `POST /generate-text` as an example:

1.  **Entry Point (`index.js`)**: The `node index.js` command starts the application. This file imports `src/app.js`.
2.  **App Setup (`src/app.js`)**: The Express server is initialized. It's configured to use the routes defined in `src/routes/generate.js`. The server starts listening for requests on the specified port.
3.  **Route Matching (`src/routes/generate.js`)**: A `POST` request arrives at `/generate-text`. The router in `generate.js` sees this and calls the `generateText` function from the controller.
4.  **Controller Logic (`src/controllers/generateController.js`)**: The `generateText` function in the controller is executed. It extracts the `prompt` from the request body. It then calls the `generateTextService` function from the service layer, passing the prompt to it.
5.  **Service Logic (`src/services/geminiService.js`)**: The `generateTextService` function in the service communicates with the Google Gemini API, sending the prompt and waiting for a response.
6.  **Response Handling**: The controller receives the result from the service. It then sends a JSON response back to the client with a `200 OK` status and the generated text, or a `500 Internal Server Error` if something went wrong.

## Installation and Usage

1.  **Install Dependencies**: If you haven't already, open your terminal in the project root and run:
    ```bash
    npm install
    ```
2.  **Set Up Environment Variables**: Make sure you have a `.env` file in the root directory with your Gemini API key and the API key required to access this server:
    ```
    GEMINI_API_KEY=your_api_key_here
    X_API_KEY=your_secret_key_here
    ```
3.  **Run the Server**:
    ```bash
    node index.js
    ```
    The server will start, and you'll see a message like: `Server ready on http://localhost:8089`.

## Deploy Aman ke Production

Gunakan prosedur ini di server Linux dari direktori repository. Aplikasi memerlukan Node.js 20 atau lebih baru. Jangan menimpa `.env` production; file tersebut tidak boleh dimasukkan ke Git. File lokal/untracked seperti `tmp-ui-test.mjs` juga jangan dihapus dengan `git clean`.

### Persiapan di repository

`package-lock.json` harus ikut di-commit bersama perubahan `package.json`. Lockfile memastikan dependency yang dipasang di server konsisten; jangan mengabaikannya atau hanya mengandalkan `node_modules` yang sudah ada.

Pada deploy pertama yang mulai melacak `package-lock.json`, file lama di server masih berstatus ignored dan dapat membuat `git pull` menolak menimpanya. Sebelum deploy pertama itu, pindahkan file tersebut ke luar repository sebagai backup:
```bash
mv package-lock.json "$HOME/package-lock.json.backup-$(date +%Y%m%d%H%M%S)"
```
Lakukan langkah ini hanya sekali; setelah lockfile sudah dilacak Git, jangan pindahkan lagi.

### Prosedur update

1. Periksa perubahan lokal dan simpan commit yang sedang berjalan untuk kebutuhan rollback:
   ```bash
   cd /path/ke/gemini-backend-api
   git status --short
   git rev-parse HEAD
   ```
   Jika ada perubahan lokal yang tidak dikenal, berhenti dan tinjau terlebih dahulu. Jangan memakai `git reset --hard` atau `git clean` untuk memaksakan update.

2. Ambil dan tinjau perubahan sebelum fast-forward:
   ```bash
   git fetch origin
   git log --oneline HEAD..origin/main
   git pull --ff-only origin main
   ```
   `--ff-only` mencegah merge otomatis pada branch production.

3. Pastikan versi Node.js dan periksa sintaks JavaScript:
   ```bash
   node --version
   node --check index.js
   find src -type f -name '*.js' -exec node --check {} \;
   ```

4. Jika `package.json` atau `package-lock.json` berubah, pasang dependency dari lockfile:
   ```bash
   npm ci --omit=dev
   ```
   `npm ci` mengganti isi `node_modules`; lakukan pada maintenance window atau di direktori release baru agar proses yang sedang melayani request tidak terganggu. Jika hanya file source yang berubah, langkah ini tidak diperlukan.

5. Restart aplikasi melalui process manager yang memang sudah digunakan server—jangan menjalankan `node index.js` sebagai proses kedua. Contoh, sesuaikan nama service/app:
   ```bash
   sudo systemctl restart gemini-backend-api
   sudo systemctl status gemini-backend-api --no-pager
   sudo journalctl -u gemini-backend-api -n 50 --no-pager
   ```
   Atau jika server memakai PM2:
   ```bash
   pm2 reload gemini-backend-api
   pm2 status
   pm2 logs gemini-backend-api --lines 50
   ```

6. Verifikasi homepage melalui domain production dan periksa log. Untuk memeriksa middleware API tanpa memanggil Gemini, request tanpa `x-api-key` seharusnya menghasilkan `401`:
   ```bash
   curl -fsS https://domain-anda/
   curl -i -X POST https://domain-anda/generate-text \
     -H "Content-Type: application/json" \
     -d '{"prompt":"deployment check"}'
   ```

Catat hash commit sebelum update. Jika perlu rollback ke versi tersebut, pastikan tidak ada perubahan lokal, lalu:
```bash
git switch --detach <hash-sebelumnya>
# Jika lockfile/dependency berubah di deploy yang gagal:
npm ci --omit=dev
```
Restart process manager dan periksa log. Setelah rollback, checkout kembali branch deployment sebelum update berikutnya (`git switch main`).

## Homepage

Opening the base URL (`GET /`) serves `public/index.html`, a public landing page styled with Tailwind CSS that documents the service and its endpoints. It is registered as static content **before** the API key middleware, so it does not require the `x-api-key` header. All API endpoints remain protected.

## Authentication

Every endpoint is protected by the `apiKeyAuth` middleware. Requests must include the server API key in the `x-api-key` header, and the value must match `X_API_KEY` from the `.env` file:

```
x-api-key: your_secret_key_here
```

Requests with a missing or invalid header receive `401 Unauthorized`. If `X_API_KEY` is not configured on the server, requests receive `500 Internal Server Error`.

Example:

```bash
curl -X POST http://localhost:8089/generate-text \
  -H "x-api-key: your_secret_key_here" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Your text prompt"}'
```

## System Instruction

All endpoints accept an optional `system` field. It is passed to the Gemini model as the `systemInstruction`, which defines the assistant's role and limits the topics it will answer. When the `prompt` falls outside that context, the model replies according to the instruction instead of answering the off-topic request.

```json
{
  "system": "Kamu adalah asisten dokter AI yang ahli dan ramah. Jawab pertanyaan medis secara profesional. Apabila ada pertanyaan diluar medis seperti kesehatan, penyakit, diagnosa, obat, perawatan, atau topik medis lainnya, tolong jawab dengan sopan bahwa kamu hanya bisa menjawab pertanyaan tentang dunia medis.",
  "prompt": "Bagaimana kabar menteri keuangan hari ini, bagaimana prospek ihsg kedepan?"
}
```

With the instruction above, the example `prompt` is out of context, so the response politely states that it can only answer medical questions.

On the multipart endpoints (`/generate-from-image`, `/generate-from-document`, `/generate-from-audio`), `system` is sent as a regular form-data text field alongside the file.

## File Uploads

The image, document, and audio endpoints accept `multipart/form-data`. Files use multer's **memory storage**, so nothing is written to disk: the buffer is base64-encoded and sent to Gemini as `inlineData` in the same request.

*   **Max file size**: 20MB, matching `client_max_body_size 20M` in the nginx config and Gemini's inline data limit. Larger files require the Gemini Files API instead.
*   **MIME validation**: each endpoint only accepts its own set of MIME types (see the endpoints below). Other types are rejected with `400`.
*   **Missing file**: `400` with a message naming the required field.
*   **File too large**: `413 File terlalu besar (maks 20MB)`.

### Testing with Postman

1.  Method `POST`, enter the endpoint URL.
2.  In **Headers**, add `x-api-key: your_secret_key_here`.
3.  In **Body**, choose **form-data**. Add a row per field and set the row **Type** correctly: `prompt` and `system` as **Text**, the file field (`image` / `document` / `audio`) as **File**.
4.  Do not set the `Content-Type` header manually; Postman generates the multipart boundary itself.

The field names must match exactly (`image`, `document`, `audio`); otherwise `req.file` is `undefined`.

## API Endpoints

*   **Generate Text**
    *   **Method**: `POST`
    *   **Endpoint**: `/generate-text`
    *   **Body**: `{ "prompt": "Your text prompt", "system": "Your system instruction" }`
    *   **Headers**: `x-api-key` (required)

*   **Generate Detail from Image**
    *   **Method**: `POST`
    *   **Endpoint**: `/generate-from-image`
    *   **Form-Data**:
        *   `prompt` (text): Your text prompt.
        *   `system` (text, optional): System instruction that constrains the model's role and behaviour.
        *   `image` (file, required): The image file. Allowed: `image/jpeg`, `image/png`, `image/webp`, `image/heic`, `image/heif`.
    *   **Headers**: `x-api-key` (required)

*   **Generate Summary from Document**
    *   **Method**: `POST`
    *   **Endpoint**: `/generate-from-document`
    *   **Form-Data**:
        *   `prompt` (text, optional): Your text prompt.
        *   `system` (text, optional): System instruction that constrains the model's role and behaviour.
        *   `document` (file, required): The document file. Allowed: `application/pdf`, `text/plain`.
    *   **Headers**: `x-api-key` (required)

*   **Generate Transcribe from Audio**
    *   **Method**: `POST`
    *   **Endpoint**: `/generate-from-audio`
    *   **Form-Data**:
        *   `prompt` (text, optional): Your text prompt.
        *   `system` (text, optional): System instruction that constrains the model's role and behaviour.
        *   `audio` (file, required): The audio file. Allowed: `audio/mpeg`, `audio/mp3`, `audio/wav`, `audio/aiff`, `audio/aac`, `audio/ogg`, `audio/flac`.
    *   **Headers**: `x-api-key` (required)
     
![alt text](img/image.png)
