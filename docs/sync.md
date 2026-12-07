# Personal vault sync

Tiller Sync is enabled starting in **0.4.0** (`sync.tillerstudio.app`). Paid Tiller Sync plans are available at [tillerstudio.app/pricing/](https://tillerstudio.app/pricing/) ($8/month on the web via Paddle; iOS App Store in-app purchase is planned alongside the Tiller Studio iOS release).

The default is **Local only**. You can use local vaults without a sync account. Connecting a vault explicitly enables an encrypted remote copy of its supported conversation data. Tiller Sync is for your own vaults and devices; it does not provide shared team vaults.

## Controls

Open the sync panel from the sidebar or the current vault's **Sync settings**. **Tiller Sync** selects the default service (`sync.tillerstudio.app`) automatically; you do not need to enter a service address. Sign in with **GitHub** or **Apple** in your browser, then return to Tiller to review your plan and expiry, connect this vault to a cloud vault you already use, or create a new one. This sync account is separate from your Claude or Codex account. Local vault management, working-folder links, sync status, manual sync and recovery review remain in the app.

## One cloud vault for all devices

Connect every device to the same cloud vault. When a device already syncs, the sync panel of another vault lists the account's cloud vaults first under **Sync with a cloud vault you already use**. Choose one, enter its encryption password, and select **Merge and connect** (just **Connect** when this vault is empty). This vault does not need to be empty: its conversations, projects and instructions are merged with the cloud vault's. If this vault already has conversations or projects, Tiller asks first, because a merge cannot be undone; back up the vault folder before you continue. A conversation present on both sides becomes one. If both sides changed the same conversation differently, mergeable histories (Codex and mergeable Claude records) are combined into one conversation while non-mergeable conflicts keep both versions, as for any other sync conflict. Conversations you deleted on this device are also deleted from the cloud vault. Differing agent instructions keep the cloud vault's version and preserve this device's version for review.

A connected vault is not switched to another cloud vault in place. To move it, **Disconnect** it in advanced settings, then connect it to the other cloud vault as above. The previous cloud vault stays unchanged and is listed as not used on this device.

Vaults are combined only this way: a local vault that already has conversations connects to a cloud vault, and both sides merge. There is no separate command to merge two local vaults. If two devices already created separate cloud vaults, choose one cloud vault to keep; on each device disconnect the vault and merge it into that cloud vault, then delete the unused cloud vault. A cloud vault already connected to another local vault on the same device cannot be connected again; disconnect that vault or remove it from the list first, so one device never continues the same conversations in two vaults.

Cloud vault names identify vaults before they are unlocked, so they are visible to the sync service; conversation data stays end-to-end encrypted. A new cloud vault takes its local vault's name, and a connected unnamed one is named after its local vault once. **Cloud vaults in this account**, in the vault manager and the sync panel, lets you rename them for every device or delete one that no local vault on this device uses. The connected cloud vault can also be renamed with the pencil beside its name. Deleting permanently removes its encrypted copy from the service. Devices still using it stop syncing; their local conversations stay, and they can connect to another cloud vault. The panel shows how many cloud vaults the account uses and its limit: 10 with a subscription or test access, 2 otherwise.

An active subscription or granted test access is required to create cloud vaults and upload changes; signing in alone does not grant write access. Use the account refresh control to check for changes. A failed access check is shown as an error rather than as a missing or expired subscription. Custom service addresses and the encrypted-folder test transport are available in advanced settings; a previously configured custom service is preserved.

To keep a cloud vault as a separate local vault instead, choose **From cloud** under the vault list in **Vault settings**, select the remote vault, and enter a local name plus its encryption password. Its local folder is assigned automatically under `Tiller Vaults` in your home folder (or the location chosen on this device); you do not need to create an empty vault first. Once the connection is prepared, the vault opens in a window of its own and downloads there. Importing keeps the current vault and its connection intact, including when it already contains conversations. Wrong credentials do not create a local folder.

New vault passwords require at least 12 characters. The password is the only way into a cloud vault: there is no recovery key, and nobody, the service included, can recover the cloud copy after the password is lost. The vault on your device and the devices already connected keep working; to sync new devices again, create a new cloud vault from the local one. Version 0.1.0 still issued a recovery key; later builds do not accept it, and changing the password removes it from the server. A connected cloud vault also offers **Change vault password**, which needs the current password. This replaces the password wrapper while preserving the vault key, ciphertext and existing connected devices. It does not revoke devices; use **Connected devices → Revoke** for that.

The service implements monthly subscription checks: expiry keeps remote content downloads available during the read grace period and prevents new uploads. Local conversations remain available. See [tillerstudio.app/pricing/](https://tillerstudio.app/pricing/) for current plan pricing and storage limits (50 GB total across up to 10 cloud vaults, up to 25 GB per vault).

## Progress and background work

Close the sync panel to continue working in other conversations. Synchronization continues, and a compact status button lets you reopen its details. Sync works file by file: only changed files are uploaded or downloaded, and a large file sends only the pieces that changed. A file that fails is retried on its own and does not hold up the rest. Conversations new to this device are listed as soon as their details arrive, with a cloud icon while their content is still on its way; the most recently used ones come down first, and each opens once it is complete.

The status line shows **Synced**, **Syncing · N to upload · M to download**, **Paused**, **Offline** (retried automatically) or **Needs attention** with the reason, such as an expired sign-in or a required app update. **Pause** stops syncing on this device until you resume it. The **Sync log** names each file by its conversation title or file name, newest first, and can be filtered to errors, skipped files or conflicts. It is kept for the current app session and can be cleared.

A conversation that is answering uploads its progress at most once a minute and the rest when the turn ends, and other devices show that it is running there. Open conversations that are idle take incoming changes right away; one that is answering takes them after its turn. Other conversations can still be opened or created. Project-folder and root changes may briefly require a wider pause to keep file locations consistent. Disconnecting, signing out, changing the password or moving working folders stop the running transfer and go ahead at once; syncing continues afterwards.

## What is encrypted and uploaded

Supported uploads include conversation history, Claude transcript snapshots, conversation metadata, project and root descriptions, supported conversation image attachments and generated image originals, and the vault’s common agent instructions (`.tiller/instructions.md`). Projects you create sync with their conversations; AI tidy-up groups are a view on each device and are not uploaded. Codex conversation history can be read and searched on another device, but its native rollout and engine database are not synchronized for resume. Working-folder files require selection in **Work file sync**; linking a root or editing a project instruction file does not select it automatically.

Generated originals use the existing local image formats and limit: PNG, JPEG, GIF or WebP, up to 20 MiB per image.

For [vault instructions](vault.md#agent-instructions), update every connected device to a version that supports the instructions editor. Older preview builds reject the new sync path. Concurrent instruction edits retain the local version as a recovery copy before applying the received version. Review it in **Agent instructions**, load it into the editor and save explicitly; the backup remains. Clearing the editor and saving syncs an empty instruction file.

The client encrypts file contents and each file's record (its path, size and pieces) before upload using AES-256-GCM. A random vault key is wrapped by a password-derived key. Password derivation uses scrypt. The server holds encrypted objects and encrypted key wrappers, not the plaintext vault key or password. It still sees operational metadata such as account/vault/device identifiers, object sizes, versions, which records belong to the same conversation (through an opaque identifier) and request timing. Tiller Sync has not had an independent third-party security audit yet.

Engine-managed credentials, app-managed API keys, sync account tokens, local path mappings, queues, automatic execution state and permission grants are excluded. Project key files such as `.env` can be selected like any other working file. Secrets already inside conversation text or attachments remain inside that encrypted history. Local vault and working files remain readable plaintext on your device.

## Choose working files

Open the current vault's **Work file sync** to browse linked working folders or add another folder. Select individual files or a whole folder. A folder selection includes future files and project key files; more specific child selections take precedence. Use **Exclude** for individual exceptions, or **Use folder setting** to remove an override. Cache, temporary, dependency-cache and Tiller-managed history/state files are excluded. Selection changes sync across devices; absolute folder mappings stay local.

On another device, link the received root to its local working folder. Selected ordinary files download there automatically. Video and audio originals download on request; choose **Download** or **Keep offline** in the file list. A video card shows whether its original is local or included, offers **Include in sync**, and can download the original before playback. File transfers use bounded chunks in the background, with a 1 GiB limit per working file. Oversized files are shown as excluded rather than blocking other sync.

Excluding a file removes its cloud reference and stops syncing it while preserving existing local originals on every device. Concurrent edits to different selection rules are combined; simultaneous include/exclude changes to the same rule keep the exclusion. Conflicting local file edits are preserved in the recovery folder before a received version is applied. Removing a local file alone does not delete its cloud copy; sync can download it again. A missing local mapping never authorizes writing into the previous device's path. Linking a different folder preserves conflicting originals there before applying cloud files. Update all connected devices before using this feature; older builds reject its new sync paths.

## Working across devices

Conversations working inside the vault continue in the same folder of each device's vault, and home-folder conversations in each device's home folder. Other working folders are linked on each device without asking: to the folder of the same name in the vault if there is one, otherwise to a new folder of the same name under the default location (`tiller-work` in your home folder, outside Documents, which OneDrive may sync). You can change that location and relink any folder. See [Working folders on other devices](vault.md#working-folders-on-other-devices). Only files selected in **Work file sync** are transferred into those folders.

The conversation menu can copy a terminal-resume command after preparing the native Claude transcript. It runs the official CLI on Tiller's Claude account, so the conversation continues with the same login and history. A conversation answering on this device keeps incoming changes until its turn ends; the rest of the vault syncs meanwhile. This does not provide a headless sync agent when Tiller is closed.

**Codex conversations received from another device continue when opened.** Opening one carries the conversation so far into a new Codex thread here, on the model and effort last chosen for Codex on this device; the native thread and its tool state on the other device are not transferred. Recovered history stays read only, regardless of its original engine.

Update every connected device before relying on these working-folder and merge features: earlier preview builds open vault-relative conversations read only.

**Update every device for per-file sync.** The first updated device to connect converts the cloud vault. Earlier builds then show "Update Tiller to keep syncing this vault." and stop syncing it until they are updated; their local conversations stay.

## Disconnect, delete, move and recover

| Action | Result |
|---|---|
| Disconnect | Stops this vault's connection and preserves both local files and the remote copy; the vault can then connect to another cloud vault |
| Delete a cloud vault | Permanently removes its encrypted copy from the service; devices still using it stop syncing and keep their local files |
| Revoke a device | Invalidates that registration; files already saved on that device remain, and it must enroll again to reconnect |
| Delete a synced conversation | Sends deletion to the connected vault and its other devices; offline devices catch up later |
| Move a working root to another vault | Moves its file selection policy, creates new conversation identities in the destination and deletes the source identities, including on the source vault's other devices; source-vault file sharing stops and external project files stay in place |
| Restore a recovery copy | Creates new read-only history without native engine resume IDs; the deleted original stays deleted and the backup remains |
| Discard a recovery copy | Permanently removes that selected local recovery backup |

Deletion wins over stale offline edits. Conflicting local content can be retained as a recovery candidate rather than silently recreating a deleted thread. Review those candidates in the panel. Valid conversation-history snapshots can be restored; other files can be inspected in the backup folder. Recovery copies are not automatically uploaded or restored. Restoring history does not restore arbitrary attachments or permission grants.

Deletion is not instant erasure of every copy: disconnected devices, independent backups and external engine history may remain. Remote unreferenced objects are collected separately. Disconnecting or signing out is not a remote-vault deletion request; use **Delete** in **Cloud vaults in this account** for that.

## Encrypted folder transport

The panel also has an experimental encrypted-folder option for local testing. Use a separate destination on **one filesystem**, outside the plaintext vault and device-state directories. Multiple isolated clients can exercise the same destination locally.

**Dropbox, OneDrive and other asynchronously replicated folders are not supported transports.** Their conflict-copy and replication behavior does not provide the serialization this transport requires. Passing local tests does not establish safety on a network filesystem or on two physical machines.

For the ordinary local folder layout and current storage paths, see [Your personal vault](vault.md).
