# Permissions and system protections

- In Privacy & Security, check enabled entries for Full Disk Access, Accessibility, Screen & System Audio Recording, Input Monitoring, Camera, Microphone, Automation (expand each controller to see its targets), Files & Folders, and Local Network as relevant. Check the exact row and switch state. Duplicate names can represent different records, and an old grant may survive uninstalling an app. If the GUI is unavailable, report which grants could not be verified.
- If requested, also check macOS updates, FileVault, firewall, lock-screen password delay, Gatekeeper, SIP, and Sharing settings. The Privacy & Security “Remote Desktop” list is separate from the Sharing switches, including Remote Login. When appropriate, use read-only commands such as `sw_vers`, `fdesetup status`, `spctl --status`, and `csrutil status`. Treat permission errors and inaccessible entries as unknown.

## Make and verify a change

Use System Settings or the owning app/package manager. Confirm the exact item and intended action before changing anything ambiguous. “Disable” keeps a record with its switch off. “Remove” removes the specific row when the interface supports it. Unloading a job stops the registration for the current runtime, and uninstalling removes software. Choose the action matching the request.

For duplicate names, verify position or another visible identifier immediately before operating. Change one target at a time and verify each result after reopening the pane. If there is no individual remove control, report the supported action and result. Avoid resetting all privacy grants or editing protected databases to remove one record. Prefer vendor uninstallers only after checking their scope, including shared drivers, backups, app data, and unrelated processes. Let the user complete any required administrator authentication.

Report what was found, what changed, and what remains unverified. If a setting reverts or produces unexpected effects, stop repeating the change and recheck the page and the exact target before further action.

Apple reference: [Login Items & Extensions](https://support.apple.com/en-gb/guide/mac-help/-mtusr003/mac).
