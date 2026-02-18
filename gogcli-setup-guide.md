# Google Workspace via gogcli

You have access to Gmail, Calendar, Drive, and Docs through gogcli (gog).

## Environment

All gog commands require these env vars:
```
GOG_KEYRING_BACKEND=file GOG_KEYRING_PASSWORD=<keyring-password>
```

## Setup (one-time, requires human help)

If gog is not yet authenticated, walk your human through these steps:

1. **Install gogcli** on your machine:
   ```
   go install github.com/steipete/gogcli@latest
   ```

2. **Create OAuth client** — Ask your human to:
   - Go to console.cloud.google.com → APIs & Services → Credentials
   - Create Credentials → OAuth client ID → Desktop app
   - Download the client_secret JSON file
   - Save it somewhere you can access (e.g. /tmp/client_secret.json or 1Password)

3. **Enable APIs** — On the SAME Google Cloud project as the OAuth client:
   - Gmail API
   - Google Calendar API
   - Google Drive API
   - Google Docs API
   
   ⚠️ The project number in client_secret.json MUST match where APIs are enabled. Mismatched projects cause 403 "API not enabled" errors.

4. **Store credentials:**
   ```
   gog auth credentials /path/to/client_secret.json
   ```

5. **Authorize** — ⚠️ This step requires a browser on the same machine. The OAuth redirect goes to 127.0.0.1, so it CANNOT be done remotely. Ask your human to run this from the machine's desktop terminal:
   ```
   GOG_KEYRING_BACKEND=file GOG_KEYRING_PASSWORD=<password> gog auth add user@domain.com --services gmail,calendar,drive,docs
   ```
   Once authorized, you can use gog remotely from then on.

## Usage

### Gmail
```bash
gog gmail search "is:unread" --limit 5        # Search messages
gog gmail read <messageId>                      # Read a message
gog gmail send --to user@example.com --subject "Subject" --body "Body"
```

### Calendar
```bash
gog calendar list                               # List upcoming events
gog calendar create primary --summary "Meeting" --from "2026-01-01T10:00:00-05:00" --to "2026-01-01T11:00:00-05:00"
gog calendar delete primary <eventId> --force
```

### Drive
```bash
gog drive ls                                    # List files
gog drive rm <fileId> --force                   # Trash a file
gog drive share <fileId> --to user --email user@example.com --role writer
```

### Docs
```bash
gog docs create "Title"                         # Create a doc
gog docs write <docId> "text"                   # Append text
gog docs write <docId> --file /path/to/file.txt # Write from file
gog docs write <docId> --file /path/to/file.txt --replace  # Replace all content
gog docs cat <docId>                            # Read doc as plain text
```

## Troubleshooting

- **403 "API not enabled"** — OAuth client and APIs are on different GCP projects. Check project number in the error vs client_secret.json.
- **"You need additional access"** — Human is logged into Cloud Console with the wrong Google account.
- **OAuth redirect fails** — Auth command was run remotely. Must run from local desktop or SSH tunnel the callback port.