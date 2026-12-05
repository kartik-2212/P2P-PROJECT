# PeerLink — Decentralised P2P Web Application

A static browser application for group chat and file sharing using WebRTC and Trystero 0.26.0, based on the supplied P2P Concept Notes.

## Run

Upload the four files to the same GitHub repository folder. Enable GitHub Pages from Settings > Pages > Deploy from a branch. Open the published HTTPS URL (including the folder path if applicable). For local testing run `python3 -m http.server 8000` in this folder and open `http://localhost:8000`.

Open two tabs or devices, enter different names and the same room and optional password. Wait for the connected count, send messages in both directions, share a small file, leave and rejoin to check history. Open a third peer to check history synchronization. Use a mobile hotspot if campus Wi-Fi blocks WebRTC.

## Architecture

GitHub Pages serves static files. Trystero uses public signaling infrastructure to introduce peers. WebRTC data channels carry chat, names, history and binary files. No custom backend or central database is required. STUN helps discover network addresses; a dedicated TURN fallback is not configured.

## Features and design challenges

- Discovery: shared room names, optional password, generated room names and invite links.
- Consistency: Lamport counters and sender IDs provide deterministic ordering; unique message IDs prevent duplicates.
- Availability: localStorage keeps chat history per room/password; peers exchange stored messages when connecting. Offline messages are available only from peers retaining a copy.
- File sharing: binary transfers up to 10 MB; received files can be downloaded during the session. Files are not persisted or synchronized for late joiners.
- Security: WebRTC encrypts transport; text is rendered using textContent or text nodes. Names are self-reported, not authenticated. Room passwords do not encrypt local storage. Do not open untrusted files.
- Scaling: full mesh is intended for small groups. Local storage has a limited quota; clearing history is local only.

## Files

- index.html: interface
- style.css: responsive styling
- app.js: room, chat, file transfer and synchronization logic
- README.md: setup, design and limitations

## Verification status

JavaScript syntax checked locally. Live signaling, cross-device connectivity and file transfer require browser testing on the deployed site; these have not been verified here. The separate assignment brief was not supplied, so requirements beyond the concept notes are not confirmed.
