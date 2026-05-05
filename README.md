(code made private)

# CS5700 Secure Reliable File Transfer

This project implements a secure and reliable file transfer protocol on top of UDP using raw sockets. Both the client and server manually construct IPv4 and UDP headers, then add a custom Phase II security layer inside the UDP payload. The result is a Secure Reliable File Transfer (SRFT) system that provides:

- Reliable delivery with sequence numbers, cumulative acknowledgements, retransmissions, and a sliding window
- Confidentiality with AES-GCM encryption
- Integrity and authentication with AEAD tags plus PSK-authenticated handshake messages
- Replay protection with sequence tracking
- End-to-end file verification with SHA-256

The codebase is organized around a shared protocol module plus separate client and server entry points.

## Files

- `SRFT_UDPClient.py`: client entry point
- `SRFT_UDPServer.py`: server entry point
- `srft_protocol.py`: shared packet, handshake, crypto, and utility logic
- `test_srft_protocol.py`: unit tests for handshake, encryption, tamper detection, replay logic, and ACK status packing
- `requirements.txt`: Python dependency list
- `srft_psk.txt`: default pre-shared key configuration
- `server_report.txt`: generated Phase II report output
- `received_file.bin`: generated client output file

## Phase II Features

### 1. Pre-shared key handshake

Before transferring file data, the client and server perform a short authenticated handshake:

1. The client sends `ClientHello` with:
   - a random 16-byte `client_nonce`
   - protocol/cipher metadata
   - an HMAC-SHA256 computed with the PSK
2. The server verifies the client HMAC and replies with `ServerHello` containing:
   - the echoed `client_nonce`
   - a random 16-byte `server_nonce`
   - a random 8-byte `session_id`
   - an HMAC-SHA256 computed with the PSK
3. Both sides derive fresh per-session keys using HKDF-SHA256 from:
   - the PSK
   - `client_nonce`
   - `server_nonce`
   - `session_id`

The implementation derives directional keys:

- `client_key`: used for encrypted client-to-server packets
- `server_key`: used for encrypted server-to-client packets

### 2. AEAD packet protection

All Phase II protocol messages after the handshake are protected with AES-256-GCM. Each encrypted packet carries:

- protocol version
- message type
- session ID
- sequence number
- acknowledgement number
- 12-byte AES-GCM nonce

The authenticated additional data (AAD) includes:

- protocol version
- message type
- session ID
- sequence number
- acknowledgement number

This prevents attackers from modifying control fields without detection.

### 3. Reliable delivery

The data transfer layer supports:

- fixed-size chunking
- sliding window transmission
- cumulative ACKs
- timeout-based retransmission
- in-order client reassembly
- duplicate and out-of-window rejection

### 4. Replay protection

Replay defense is implemented by tracking accepted sequence numbers inside a moving replay window. Packets are dropped if they are:

- duplicates
- too old for the receiver window
- outside the accepted sequence range

### 5. End-to-end SHA-256 verification

After all DATA packets are acknowledged, the server sends a final encrypted digest packet containing `SHA-256(file_bytes)`. The client:

- computes SHA-256 over the reconstructed file
- compares it to the protected digest
- writes the output file only if the digest matches

### 6. Attack modes for required testing

The server supports built-in attack simulation with:

- `--attack tamper`: flips bits in one protected DATA packet
- `--attack replay`: resends one previously valid packet later in the transfer
- `--attack inject`: sends one forged packet encrypted with the wrong key

### 7. Multi-threading

File I/O, that is, reading the file on the server end and writing to file on the client end, are handled on different threads than all other functions.

### 8. Packet loss simulation

The server can simulate outbound packet loss without requiring OS-level network shaping:

- `--packet-loss <percent>` or `--loss-percent <percent>`: drops consecutive outbound DATA, DIGEST, and FIN packet attempts until the configured percentage of the planned transfer packet count has been reached

Example:

```powershell
python .\SRFT_UDPServer.py --packet-loss 10
```

This exercises the timeout and retransmission logic by making the server compute the target number of drops from the planned transfer size. For example, a 100-packet transfer with `--packet-loss 10` drops the first 10 transfer packet attempts, then allows later retransmissions and control packets through.

## Requirements

### Python

- Python 3.10 or newer is recommended

### Python packages

Install dependencies with:

```powershell
python -m pip install -r requirements.txt
```

The only external dependency currently required is:

- `pycryptodome==3.23.0`

### Raw socket privileges

This project uses `SOCK_RAW`, so elevated privileges are required.

- On Windows: run PowerShell or Command Prompt as Administrator
- On Linux/macOS: run with `sudo` if required by the OS
- On EC2: run with `sudo`

## How To Run

If IP addresses are not specified as arguments, it uses the IP addresses of our AWS EC2 instances by default. Run SRFT_UDPServer.py on the "5700 Final Project Server" instance and SRFT_UDPClient.py on the "5700 Final Project Client" instance.

The tests for different file sizes were done by simply specifying the file of the desired size as the filename in the client command.

### Localhost test on one machine

The repository includes `test.txt`, which can be used as a simple transfer target.

Start the server in one terminal:

```powershell
python .\SRFT_UDPServer.py --listen-ip 127.0.0.1 --port 12000
```

Start the client in another terminal:

```powershell
python .\SRFT_UDPClient.py test.txt --server-ip 127.0.0.1 --client-ip 127.0.0.1 --server-port 12000 --output received_file.bin
```

If the transfer succeeds:

- the client writes `received_file.bin`
- the server writes `server_report.txt`
- the client prints SHA-256 match status

### Running an attack-mode test

Tamper test example:

```powershell
python .\SRFT_UDPServer.py --attack tamper
python .\SRFT_UDPClient.py test.txt
```

Replay test example:

```powershell
python .\SRFT_UDPServer.py --attack replay
python .\SRFT_UDPClient.py test.txt
```

Forged injection test example:

```powershell
python .\SRFT_UDPServer.py --attack inject
python .\SRFT_UDPClient.py test.txt
```

### Wrong-PSK test

To test authentication failure, run one side with a different PSK file:

```powershell
python .\SRFT_UDPServer.py --psk-file .\srft_psk.txt
python .\SRFT_UDPClient.py test.txt --psk-file .\wrong_psk.txt
```

Expected result:

- handshake fails
- no valid file output is written

## Command-Line Options

### Server

```text
python SRFT_UDPServer.py [options]
```

Options:

- `--listen-ip`: server IPv4 address to use in raw packets, defaults to our server EC2 instance's address
- `--port`: UDP server port, default `12000`
- `--psk-file`: path to the PSK file, default `srft_psk.txt`
- `--report-file`: report output path, default `server_report.txt`
- `--timeout`: retransmission timeout, default `0.5`
- `--window-size`: sender window size, default `5`
- `--attack {none,tamper,replay,inject}`: built-in attack mode, default `none`
- `--packet-loss` / `--loss-percent`: simulated outbound packet loss percentage, default `0`

### Client

```text
python SRFT_UDPClient.py <filename> [options]
```

Arguments and options:

- `<filename>`: remote filename requested from the server
- `--server-ip`: server IPv4 address, defaults to our server EC2 instance's address
- `--client-ip`: client IPv4 address, defaults to our client EC2 instance's address
- `--server-port`: server port, default `12000`
- `--client-port`: client source port, default `49152`
- `--psk-file`: path to the PSK file, default `srft_psk.txt`
- `--output`: client output path, default `received_file.bin`
- `--timeout`: retransmission timeout, default `0.5`
- `--window-size`: receiver window size, default `5`

## Expected Output

### Client console

The client reports whether:

- the handshake completed
- the transfer finished
- the final SHA-256 matched
- any AEAD failures or replay drops were observed

### Server report

The server writes `server_report.txt` in the required Phase II format:

- transferred file name
- transferred file size
- number of packets sent from the server
- number of retransmitted packets
- number of packets received from the client
- transfer duration
- security enabled status
- handshake status
- AEAD authentication failures
- replay drops
- SHA-256 match status

## Protocol Design Summary

### PSK Configuration

The default PSK is stored in `srft_psk.txt`.

Supported formats:

- raw text
- `hex:<hex-encoded-bytes>`
- `base64:<base64-encoded-bytes>`

Example:

```text
hex:3d6c4b8ef27411f8d6f7cd94049ac1d2838f62f4b28fce8fc769119da8397c55
```

Both the client and server must use the same PSK for the handshake to succeed.

### Packet types

The implementation uses these SRFT message types:

- `ClientHello`
- `ServerHello`
- `REQUEST`
- `DATA`
- `ACK`
- `DIGEST`
- `FIN`

### Transport layering

Each packet is layered as:

1. IPv4 header built manually
2. UDP header built manually
3. SRFT Phase II payload

For encrypted packets, the SRFT payload is:

1. SRFT packet header
2. AES-GCM ciphertext
3. AES-GCM authentication tag

### Reliability model

The server is the sender for file contents and uses:

- fixed chunk size
- cumulative ACKs
- timeout-driven retransmissions
- a Go-Back-N style resend of outstanding packets on timeout

The client:

- buffers in-window packets
- reassembles only in-order bytes into the output stream
- rejects duplicates and packets outside the replay window

## Testing

### Unit tests

Run protocol unit tests with:

```powershell
python -m unittest test_srft_protocol.py
```

These tests cover:

- handshake creation and validation
- session key derivation
- AES-GCM encrypt/decrypt round-trip
- tamper detection
- replay tracker behavior
- ACK status serialization

## Limitations

- The raw socket implementation generally requires administrator or root privileges.
- The code was designed for the project scope, not for Internet-facing production deployment.
- Timeout values are fixed rather than adaptive.
- The sender currently uses timeout-based retransmission without more advanced congestion control.
- The built-in attack modes are intentionally small and deterministic, intended for testing rather than full adversarial simulation.
- If the requested file does not exist on the server, the server currently transfers an empty file and its digest rather than sending a separate file-not-found control packet.

## Lessons Learned

- Building reliability and security separately makes the code much easier to reason about than mixing both concerns in the same functions.
- AEAD is a much cleaner fit for packet protection than manually combining encryption and a separate MAC.
- A short PSK-based handshake is enough to provide fresh per-session keys while keeping the protocol simple.
- Replay protection has to be considered at the packet-processing level, not only at the digest-verification stage.

## Future Improvements

- Add explicit error/control packets for missing files and handshake failures
- Add adaptive timeout estimation
- Add selective repeat instead of resending the entire outstanding window on timeout
- Add structured logging for easier demos and debugging
- Add integration tests that exercise a full client/server exchange automatically
- Add configuration files for deployment settings rather than relying only on CLI arguments
