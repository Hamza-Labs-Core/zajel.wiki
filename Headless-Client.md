# Headless Client

The Zajel headless client is a pure-Python implementation of the Zajel P2P protocol. It is used for E2E testing (as `HeadlessBob`), protocol validation, and as a reference implementation. It lives at `packages/headless-client/`.

## Architecture

```mermaid
graph TB
    subgraph "ZajelHeadlessClient (client.py)"
        API["High-Level API<br/>connect, pair_with, send_text,<br/>create_channel, create_group, etc."]
    end

    subgraph "Core Services"
        SIG["SignalingClient<br/>(signaling.py)<br/>WebSocket + pairing protocol"]
        WEBRTC["WebRTCService<br/>(webrtc.py)<br/>aiortc peer connections"]
        CRYPTO["CryptoService<br/>(crypto.py)<br/>X25519 + ChaCha20-Poly1305"]
        PROTO["Protocol<br/>(protocol.py)<br/>Message framing"]
    end

    subgraph "Feature Services"
        CHAN["ChannelCryptoService<br/>(channels.py)<br/>Ed25519 + HKDF + ChaCha20"]
        GRP["GroupCryptoService<br/>(groups.py)<br/>Sender key encryption"]
        FT["FileTransferService<br/>(file_transfer.py)<br/>Chunked file transfer"]
        MEDIA["Media Sources<br/>(media/)<br/>Audio/video for calls"]
    end

    subgraph "Storage"
        PS["PeerStorage<br/>(peer_storage.py)<br/>SQLite peer persistence"]
        CS["ChannelStorage<br/>(channels.py)<br/>In-memory channel state"]
        GS["GroupStorage<br/>(groups.py)<br/>In-memory group state"]
    end

    subgraph "Events"
        EE["EventEmitter<br/>(hooks.py)<br/>Hook system for events"]
    end

    API --> SIG
    API --> WEBRTC
    API --> CRYPTO
    API --> PROTO
    API --> CHAN
    API --> GRP
    API --> FT
    API --> MEDIA
    API --> PS
    API --> CS
    API --> GS
    API --> EE
```

## Module Reference

### `client.py` - ZajelHeadlessClient (1435 lines)

The main orchestrator. Provides the high-level async API:

```python
client = ZajelHeadlessClient(
    signaling_url="wss://signal.example.com",
    name="MyClient",
    auto_accept_pairs=True,
    log_level="DEBUG",
    ice_servers=[...],  # STUN/TURN configuration
)

# Connect and get pairing code
code = await client.connect()

# Pair with another peer
peer = await client.pair_with("ABC123")

# Messaging
await client.send_text(peer.peer_id, "Hello!")
msg = await client.receive_message(timeout=30)

# Channels
channel = await client.create_channel("My Channel", "Description")
invite_link = client.get_channel_invite_link(channel.id)
await client.publish_channel_message(channel.id, "Hello subscribers!")

# Groups
group = await client.create_group("My Group")
await client.send_group_message(group.id, "Hello group!")

# Files
await client.send_file(peer.peer_id, "/path/to/file.pdf")
received = await client.receive_file(timeout=60)

# Calls
call = await client.start_call(peer.peer_id, with_video=False)
await call.record_audio(duration=5.0)
await call.hangup()

# Disconnect
await client.disconnect()
```

Key data classes:

- `ConnectedPeer` -- peer_id, public_key, display_name, is_initiator
- `ActiveCall` -- call_id, peer_id, with_video, is_outgoing, recorder
- `ReceivedMessage` -- text content from a peer

### `signaling.py` - SignalingClient (527 lines)

WebSocket client for the Zajel signaling protocol:

- Connection registration (sends pairing code + public key)
- Pairing flow: request, accept/reject, match
- WebRTC signaling relay: offer, answer, ICE candidates
- Call signaling: offer, answer, reject, hangup, ICE
- Rendezvous registration for trusted peer reconnection
- Heartbeat keepalive (30-second interval)

Key data classes:

- `PairRequest` -- from_code, from_public_key, proposed_name
- `PairMatch` -- peer_code, peer_public_key, is_initiator
- `WebRTCSignal` -- signal_type, from_code, payload
- `CallSignal` -- type, from_code, payload

Pairing code format: 6 characters from `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` (same as the Dart app).

### `crypto.py` - CryptoService

Implements cryptographic operations compatible with the Flutter app:

- **X25519 key exchange (ECDH)**: Generates ephemeral key pairs, performs Diffie-Hellman
- **HKDF-SHA256 key derivation**: Derives 32-byte session keys with info `zajel_session`
- **ChaCha20-Poly1305 AEAD**: Encrypts/decrypts messages with 12-byte nonces
- **Meeting point derivation**: Computes daily and hourly meeting points from shared secrets (for trusted peer reconnection)

Constants (matching the Dart app):

| Constant | Value |
|----------|-------|
| `NONCE_SIZE` | 12 |
| `MAC_SIZE` | 16 |
| `HKDF_INFO` | `b"zajel_session"` |
| `DAILY_PREFIX` | `"day_"` |
| `HOURLY_PREFIX` | `"hr_"` |

### `protocol.py` - Message Protocol (138 lines)

Message framing for WebRTC data channel communication:

- **Data channel labels**: `messages` (text), `files` (file transfer) -- matching `lib/core/constants.dart`
- **Message types**: `handshake`, `text`, `file_start`, `file_chunk`, `file_complete`
- **Parse logic**: JSON control messages vs. encrypted text (base64 ciphertext)

### `channels.py` - Channel Support (656 lines)

Full channel implementation:

- **Key generation**: Ed25519 signing keypair + X25519 encryption keypair
- **Invite links**: `zajel://channel/` prefix, base64-encoded manifest + decryption key
- **Manifest model**: Matches the Dart `ChannelManifest` (name, description, admins, rules)
- **Chunk model**: 64 KB chunks with Ed25519 signatures
- **Encryption**: HKDF-derived key from X25519 secret + ChaCha20-Poly1305 AEAD
- **Channel rules**: replies_enabled, polls_enabled, max_upstream_size, allowed_types

Key classes:

- `ChannelManifest` -- id, name, description, signing_public_key, encryption_public_key, admins, rules
- `ChannelRules` -- replies_enabled, polls_enabled, max_upstream_size, allowed_types
- `OwnedChannel` -- manifest + private keys (for publishing)
- `SubscribedChannel` -- manifest + decryption key (for subscribing)
- `Chunk` / `ChunkPayload` -- content delivery units
- `ChannelCryptoService` -- encrypt/decrypt/sign/verify operations
- `ChannelStorage` -- in-memory storage of owned + subscribed channels

Channels use VPS relays (not direct P2P). Content is chunked, encrypted, signed, and relayed through the signaling server.

### `groups.py` - Group Support (312 lines)

Full-mesh P2P group implementation:

- **Sender key encryption**: Each member has a ChaCha20-Poly1305 sender key shared with all other members
- **Group model**: Up to 15 members (`MAX_GROUP_MEMBERS`)
- **Invitation protocol**: `ginv:` prefix for invitations, `grp:` prefix for group messages
- **Message storage**: In-memory with author tracking

Key classes:

- `Group` -- id, name, self_device_id, members, created_at
- `GroupMember` -- device_id, display_name, public_key, joined_at
- `GroupMessage` -- id, group_id, author_device_id, content, timestamp
- `GroupCryptoService` -- encrypt/decrypt with sender keys
- `GroupStorage` -- in-memory group + message storage

### `webrtc.py` - WebRTC Service

Uses `aiortc` for peer connections:

- STUN/TURN ICE server configuration
- Data channel setup (`messages` + `files` channels)
- Audio/video track management for calls
- ICE candidate exchange

Default ICE servers: `stun:stun.l.google.com:19302`

### `file_transfer.py` - File Transfer Service

Chunked file transfer over the `files` data channel:

- 4096-byte chunks
- File start/chunk/complete message protocol
- Progress tracking via `FileTransferProgress`

### `media/` - Media Sources

Test media sources for call E2E testing:

- `SineWaveSource` -- generates a sine wave audio track
- `FileAudioSource` -- plays audio from a file
- `ColorBarSource` -- generates a color bar video track
- `FileVideoSource` -- plays video from a file
- `MediaRecorder` -- records incoming media to file

### `hooks.py` - Event System

`EventEmitter` class for subscribing to protocol events:

- `on_message` -- received a text message
- `on_file` -- received a file
- `on_call_offer` -- incoming call
- `on_channel_content` -- new channel content
- `on_group_message` -- new group message
- `on_group_invitation` -- invited to a group

### `peer_storage.py` - Peer Persistence

SQLite-backed storage for paired peer information:

- `StoredPeer` -- peer_id, public_key, display_name, shared_secret
- Persists across sessions for trusted peer reconnection

## HeadlessBob (E2E Integration)

`HeadlessBob` is defined in `e2e-tests/conftest.py` and wraps `ZajelHeadlessClient` for use in synchronous pytest tests:

- Runs the async event loop in a background thread
- Exposes synchronous methods: `connect()`, `pair_with()`, `send_text()`, `receive_message()`, etc.
- All methods have configurable timeouts (default 120s for general ops, 30s for receives)
- The `headless_bob` fixture creates an instance with `auto_accept_pairs=True`, connects to the signaling server, and yields the pairing code

### HeadlessBob API

| Method | Description |
|--------|-------------|
| `connect()` | Connect to signaling server, returns pairing code |
| `pair_with(code)` | Pair with a specific code, returns `ConnectedPeer` |
| `wait_for_pair(timeout)` | Wait for incoming pair (used with auto_accept_pairs) |
| `send_text(peer_id, text)` | Send encrypted text message |
| `receive_message(timeout)` | Wait for and return next received message |
| `send_file(peer_id, path)` | Send a file |
| `receive_file(timeout)` | Wait for and return next received file |
| `create_channel(name, desc)` | Create a new channel |
| `get_channel_invite_link(id)` | Get the `zajel://channel/...` invite link |
| `publish_channel_message(id, text)` | Publish to a channel |
| `subscribe_channel(link)` | Subscribe via invite link |
| `create_group(name)` | Create a new group |
| `send_group_message(id, text)` | Send message to group |
| `wait_for_group_message(timeout)` | Wait for next group message |
| `wait_for_group_invitation(timeout)` | Wait for group invitation |
| `disconnect()` | Disconnect from signaling and stop event loop |

## Unit Tests

The headless client has its own unit tests at `packages/headless-client/tests/`:

```bash
pip install -e packages/headless-client[dev]
pytest packages/headless-client/tests/ -v --timeout=30
```

Fixtures in `tests/conftest.py`:

- `alice_crypto` -- initialized `CryptoService` for Alice
- `bob_crypto` -- initialized `CryptoService` for Bob
- `paired_crypto` -- both services with established shared session keys

## Dependencies

The headless client relies on:

- `aiortc` -- Pure Python WebRTC implementation
- `websockets` -- WebSocket client for signaling
- `cryptography` -- X25519, Ed25519, ChaCha20-Poly1305, HKDF
- `aiosqlite` -- Async SQLite for peer storage

All dependencies are MIT/BSD/Apache-2.0 licensed (no GPL/AGPL).
