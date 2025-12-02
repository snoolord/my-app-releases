# my-app Releases

This is the official release channel for my-app.

## About This Repository

This repository hosts signed release artifacts and update manifests for the my-app desktop application. The app uses Tauri's auto-updater to check for new versions and download updates securely.

## Files in Each Release

Each release contains:
- `.dmg` - macOS disk image for direct download
- `.app.tar.gz` - Compressed app bundle for auto-updates
- `.app.tar.gz.sig` - Cryptographic signature for update verification
- `latest.json` - Update manifest used by the auto-updater

## Auto-Update Process

1. The app checks this endpoint on startup:
   `https://github.com/snoolord/my-app-releases/releases/latest/download/latest.json`

2. If a newer version is available, users are prompted to update

3. Updates are downloaded, verified with the signature, and installed automatically

## Publishing a Release

Releases are created using the `yarn release` command, which:
1. Builds the app with signing
2. Generates update artifacts
3. Creates a draft release
4. Uploads all files

After review, releases are manually published to make them available to users.

## Testing Updates

See the `TESTING_UPDATES.md` file in the main application repository for step-by-step testing instructions.
