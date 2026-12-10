# Photo Uploader

An upload form with a real progress bar, built to show how upload progress actually works.

## What it does

- The front end sends the file with `XMLHttpRequest` so `upload.onprogress` can drive the bar.
- `upload.php` receives the file, waits 2 seconds on purpose (so the progress is visible on a local machine), then moves it into `files/` with a timestamp prefix to avoid collisions.
- The bar reports percentage and completion state.

## Stack

PHP on the server, vanilla JavaScript on the client.

## Run it

Needs a PHP-capable server:

```bash
php -S localhost:8000
```

Then open `http://localhost:8000` and create a writable `files/` directory.

## Note

The 2-second `sleep()` in `upload.php` is a demo aid. Remove it for real use, and add file-type and size validation before this touches a public server.
