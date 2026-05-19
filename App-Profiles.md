# App Profiles

Oven supports multiple **Profiles** so you can maintain completely isolated settings on a single Mac. Each profile has its own VMs, IPSW storage, Packer templates, and metadata.

<img width="1012" height="600" alt="Preferences - Profiles" src="https://github.com/user-attachments/assets/50c29920-1ac2-4627-a845-24eaad8e12dd" />


---

## Why Use Multiple Profiles?

Common use cases:

- **Separate teams** — one workspace for iOS CI and another for macOS QA
- **Separate environments** — a production image workspace and a development/experimental profile
- **Different Tart homes** — keep VM disk images on separate drives or partitions
- **Clean slate testing** — spin up a blank profile to test build configurations without touching existing VMs

---

## What Each Workspace Isolates

| Resource | Per Profile |
|---|---|
| Tart VMs | Yes — each workspace points to its own `TART_HOME` |
| IPSW files | Yes — separate download directory |
| Packer templates | Yes — separate templates directory |
| VM metadata | Yes — separate metadata database |
| App settings (tools, notifications, integrations) | No — shared across all profiles |

Registry credentials, Jamf servers, and notification settings are global and apply to all profiles.

---

## Creating a Profile

1. Open the app preferences.
2. Go to the Profiles tab.
3. Click **Add Profile**.
4. Fill in:
   - **Name** — display name for this workspace
   - **TART_HOME** — directory where Tart will store VMs for this workspace (e.g., `~/.tart-ci/`)
   - **IPSW Storage Root** — where to download firmware for this workspace
   - **Packer Templates Root** — where to store Packer templates
5. Click **Create**.
6. Go back to the main app. At the top of the sidebar, click on the profile picker to select the new profile.

---

## Switching Profiles

Click the workspace picker in the sidebar and select a profile from the list. The switch is instant — all lists (VMs, Base VMs, Installers) update to show the contents of the selected profile.

---

## Default Profile

The **Default** workspace is created automatically on first launch. It uses the default storage paths from your initial onboarding setup. It cannot be deleted.

---

## Editing a Profile

1. Open the profile picker.
2. Click the pencil icon next to the profile you want to edit.
3. Update the name or storage paths.
4. Click **Save**.

> Changing storage paths does not move existing files. If you point a workspace to a new directory, it will appear empty until you populate it or adjust the path back.

---

## Deleting a Profile

1. Open the app preferences.
2. Go to the Profiles tab.
2. Click the ... icon next to the profile.
3. Click on Delete.

Deleting a profile removes the workspace configuration from Oven. **It does not delete files on disk** — VMs, IPSWs, and templates in the workspace's directories are untouched.

---

## Tips

- Use descriptive names like "macOS CI — Sequoia" or "QA — Sonoma" to quickly identify profiles.
- Point different profiles to different physical drives to spread large VM storage across disks.
- If you share a Mac with teammates (uncommon but possible), profiles can segment each person's VMs cleanly.
