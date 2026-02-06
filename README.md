# New-Login

A minimal QR-based login flow that creates a one-time session QR code and self-destructs after the first scan.

## Supabase setup

Create a table called `qr_sessions` with the following columns:

- `id` (text, primary key)
- `path` (text)
- `scanned` (boolean, default `false`)
- `scanned_at` (timestamp, nullable)
- `created_at` (timestamp, default `now()`)

Update the Supabase URL and anonymous key in both `index.html` and `john.html`.

## Usage

Open `index.html`, generate a QR code, and scan it on a device. The scan page updates Supabase and deletes the record, and the original page removes the QR code after it detects the session is consumed.
