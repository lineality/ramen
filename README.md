
**Note: This project \[Ramen\] is a 3-Day Frankenshtein Experiment-Build, not (yet) a thoroughly tested application.**

### Ramen
- Ramen: It's like an instant messenger, in a terminal.
- To configure, you manually setup (~once) with shared ip and 'pad' files with your team-members.

![With Noodles](/sample_data/ramen_LA_2021.webp)

*"2, 2, 4, and Noodles!"*

*[See clips](https://www.youtube.com/results?search_query=bladerunner+noodles+scene)*


#### Steps
1. ~Install Ramen from git repo
2. Setup 1: 'ramen --setup' starts Setup-Wizard
3. Setup 2: Share IP and pads with collaborators
4. Run: ramen -> Type Stuff
5. Quit: esc -> q


## About Ramen: 
- Peer-to-peer instant-messenger: Type & Enter to send text; 'esc' then 'q' to quit
- Text-User-Interface (TUI) in terminal 
- Vertical Japanese-style text lanes
- Designed for kana/kanji (but any UTF-8 works)
- Using ipv6 works across public-internet WAN connections / Using ipv4 works within LAN (Local Area) networks.
- Encrypted with pre-shared One-Time Pads over User Datagram Protocol (UDP) 
- Experimental: Not guaranteed to work on every platform or terminal stack
- Built for POSIX systems (pad generation reads `/dev/urandom`)
- Written in Rust; designed to be modular and easy to modify


#### Setup Overview:
- Run a one-time setup Wizard (share IP addresses, UDP ports, collaborator IDs, and One-Time Pad files) with your collaborators (up to 8 per team)
- Future updates can be made, e.g. if someone changes their connection-IP.

---

## Guide & Steps

### 1. Build Your Own Executable Binary
- Get Rust from the official source: https://rustup.rs/
- Use a Debug-Build to debug your connections, if needed: debug builds display an orange warning banner and give you a window to see (verbose) log diagnostics
- Use a production-release build for normal use. Production-errors are terse for security (see Rust Policy markdown doc for more).

#### Build Production-Release with:
```sh
# Generic Production-Release Build
cargo build --release
# or:
cargo build --profile release-performance
# or smaller binary:
cargo build --profile release-small
```

#### Test with:
```bash
# Run Rusts Linter
cargo clippy --all-targets

# Run Unit-Tests
cargo test
cargo test --release
cargo test --profile release-performance
# check formatting
cargo fmt --check
```

The executable is written to `target/<profile>/ramen`. You can run it directly, copy it to a chosen directory, or 'install' the program to run from a terminal command (posix). See section below for more details on 'installing.'



### 2. Wizard: Setup Team Connections using Interactive Setup-Wizard

Use the 'setup' cli flag to start the wizard, you can do this is two ways:
- 1. Using cargo:
```sh
cargo run -- --setup
```
- 2. Using a precompiled binary
```sh
./target/release/ramen --setup
```
Note: Don't try to run Ramen before you are all set up.

The Wizard is a bit wordy, but it should guide you through each step, including what to share with team-members and how.

- Note: 'pads' are the files used to encrypt and decrypt your files (so-named after pairs of old-fashioned paper note pads)

The Wizard will set up your file-system, where you want it to be on your system:
- A self-contained profile directory (you pick where)
- `ramen.toml` - your profile configuration, you can modify this later if you want
- `<you>_to_<peer>_pad/` - your outbound send pad (one for each team member)
- `remote_collab/<peer>/` - folder(s) for the pads your collaborator gives you
- `share/<peer>/remote_collab/<you>/<you>_to_<peer>_pad/` - per pad, a byte-identical copy to give to your team members (`<peer>`s, or 'remote-collaborators')

Each team-member uses one unique integer ID (`1` to `15`) and unique ASCII name: these must be the same across the ramen.toml files for every team member, so you can all sync. But you can pick a 'display-name' saying whatever you want on your own TUI.


### 3. Exchange Pads Out-of-Band

"Out of band" is the technical way of saying that Ramen does not send your security information inside the Ramen network tool. You need to share your pad outside of Ramen ("out of band") such as a flash drive exchanged in person or a trusted end-to-end encrypted transfer, etc. You share with them, and they share with you. When each pair of team-member share a pair of matching pads, then you can start up Ramen. 

1. You share with THEM: Give each collaborator the folder inside your `share/<peer>/` directory.
2. THEY share to you: Place the pad folder each collaborator gives you at:
   `<your_profile>/remote_collab/<peer>/<peer>_to_<you>_pad/`

**Important:** For security, when Ramen boots up and initializes it checks for any share-copies of pads: if it finds any (for security) ramen carefully scrubs those files off your hard-drive: So don't try to run Ramen before you share your pads... or you will need to made a new set (though making a new set is easy): On boot, Ramen automatically zero-overwrites and deletes `<your_profile>/share/` before binding any UDP socket so that duplicate pad material does not remain on disk.

### 4. Run Ramen

- *After* all your team-member pad-pairs are shared... you can start Ramen!
- IF you did not store your files next to the binary-executible file, you will need to use a flag to tell Ramen where you files are (see below).

#### If Installed
```sh
ramen
```

#### From executable (Not 'installed')
```sh
./target/release/ramen
```

#### If your profile is stored outside `<executable_dir>/profiles/local_users/`, pass its absolute path:

```sh
./target/release/ramen --user-profile /absolute/path/to/profile
```

Other flags: `--help` (usage guide)


### 5. Controls & Workflow
Ramen is a simple team text system:
- What anyones types & sends gets sent to everyone.
- There is no history.
- You can see if there is a connection-issue with anyone (green, yellow, red traffic light above their 'lane')
- You can reset a connection with a specific team-member.
- 'esc' then 'q' to quit

- **Send a message:** Type UTF-8 text (Japanese Kana/Kanji or ASCII) and press `Enter`.
- **Command menu:** Press `Esc` to open or close the menu (accepts both ASCII and full-width Japanese keys):
  - `Q` / `Ｑ` — Quit cleanly
  - `R` / `Ｒ` — Redraw terminal
  - `1`–`8` / `１`–`８` — Request or confirm a two-party traffic-light reset for that collaborator
  - `Enter` or `Esc` — Return to chat

#### Health-Status of Each Connection
For security, or sanity about lost-packets, each connection has a ~block-chain like shared-history, so if there is any difference in perception of the 'history' between what each person thinks was sent, then your 'traffic light' turns red. Yellow(/amber) means a reset was requested, feel free to chat about it before resetting (e.g. ask if they tried but failed to send something).

**Lane traffic lights:** `·` untested (not yet fully connected), `■` healthy (rolling chain confirmed), `▲` reset requested, `✕` broken (missed packet gap or mismatch).

---

## Practical Tips

### Choosing a Pad Size
Back in the 1950s and 1960s, memory was so scarce that storing a 'pad' on your computer for network encryption would have been infeasible. But as of the 2020s people very often casually share single image files that are large enough to be worth years of text-exchange-pad encryption, and they think nothing of it. So let's bring back the gold standard for simple, understandable, encryption: the One Time Pad. 

How big a pad do you want or need? (Note: Remember, during setup you have two copies of each pad, after starting Ramen those share-copies are deleted. So during setup your hard-drive needs to store 2x what you later use (e.g. in case you want super-massive pad-sets!).)

Each 118-byte UDP packet carries 94 bytes of text-payload + 24 bytes of wire overhead (6 bytes header + 2 bytes encrypted control/rolling + 16 bytes Poly1305 tag = 118 bytes); the 128-byte pad line supplies 94 bytes for payload encryption plus 34 bytes that go into encrypting the 2 control bytes and keying Poly1305 (96 + 32 = 128). Read the docs and code if you are interested!). One packet you send corresponds to one 'Line' of a 'Page' file (which you can think of as a page torn from a pad, or a line crossed off a page). 'Lines' are packed 256 per 32 KiB in each `page_NNN` files, which goes well with 4 KiB disk blocks. もったいない bytes! 



| Size | Lines (Packets) | Approximate 1-Year Pace | Disk per Copy |
|---|---:|---|---:|
| 1 page | 256 Lines | Quick test / short session | 32 KiB |
| 32 pages | 8,192 Lines | ~22 packets/day | 1.0 MiB |
| 64 pages (default) | 16,384 Lines | ~45 packets/day | 2.0 MiB |
| 128 pages | 32,768 Lines | ~90 packets/day | 4.0 MiB |
| 1 full pad (256 pages) | 65,536 Lines | ~180 packets/day | 8.0 MiB |

Note: You can generate and share a new padset with another team-member any time (as far as Ramen is concerned).


### Networking Details for Different Types of Setup: Same Machine, Same Local Network, and Internet: IPv4 versus IPv6
- All endpoints in a single `ramen.toml` must use the same IP family (`ip_type = "ipv6"` or `ip_type = "ipv4"`).

- **Testing both ends on the same machine:** Use loopback (`127.0.0.1` for IPv4 or `::1` for IPv6) with two different ports (for example `41001` and `41002`).
- **Same local area network:** Listen on `0.0.0.0` (IPv4) or `::` (IPv6) locally, and enter your collaborator's local network address (for example `192.168.1.20` for IPv4, or a Unique Local `fd00::/8` or Global `2000::/3` address for IPv6). Do not use `fe80::` link-local IPv6 addresses.
- **Over the Internet — IPv4 versus IPv6:**
  - **IPv4:** Home routers typically perform Network Address Translation (NAT), so accepting incoming UDP packets requires manual router port-forwarding on your listening UDP port (or connecting over a virtual private network).
  - **IPv6:** Hosts receive globally routable addresses (`2000::/3`) with no NAT or port-forwarding, provided both sides have IPv6 connectivity and permit inbound traffic on their chosen UDP port through host and router firewalls. Modern operating systems often send outbound IPv6 packets from temporary Privacy Extension addresses; Ramen handles this automatically once packets authenticate.

### Customizing The Look: Display Names and Colors

You can edit `self_display_name`, `peer_N_display_name`, and the RGB palette keys (`tui_info_rgb`, `tui_info_bg_rgb`, `tui_text_rgb`, `tui_input_rgb`) directly in `ramen.toml` at any time.

---


## Security Under the Hood: Ways that Ramen's Design Tries to Account for Known Security Threats 
- (This summary-section mostly written by Gemini Neon, based on code and docs.)
- "RMN" Below refers to the specific error-code within Ramen.
 
#### Cryptographic and Wire-Level Attacks
* **Eavesdropping and "Harvest Now, Decrypt Later" (including future quantum computers):** Each packet body is encrypted with a unique 96-byte One-Time Pad slice drawn from `/dev/urandom`, with strictly separate send and receive pad directories (`RMN-114`) so no pad bytes are ever reused.
* **Guarding Against Known-Plaintext and Bit-Flipping (Message Malleability) Attacks:** Plain XOR One-Time Pads are normally vulnerable to attackers flipping ciphertext bits to alter known plaintext. Ramen prevents this by authenticating every 118-byte datagram (header plus ciphertext) with a single-use 32-byte RFC 8439 **Poly1305** key in Encrypt-then-MAC order, rejecting any single-bit modification (`RMN-34`).
* **Guarding Against Authentication Timing Side-Channel Attacks:** Poly1305 tag verification runs in constant time across all 16 bytes without early exit, preventing attackers from inferring tag bytes by measuring response timing.
* **Guarding Against Message-Length Meta-Data Analysis**: Message-Length Fingerprinting (Within a Single Packet): Every wire datagram is padded to a fixed 118 bytes (94-byte zero-padded payload before encryption), hiding the exact byte length of short messages. In some cases message length leaks information about the content; if length is standardized this attack surface is removed. 
* **Guarding Against Covert Trailing-Byte Injection and Malformed Unicode:** After authentication and decryption, Ramen enforces strict NUL-tail padding (`RMN-36`, rejecting any non-zero byte after the first padding zero) and strict UTF-8 validation (`RMN-35`).

#### Replay, Delay, Ordering, and Censorship Attacks
* **Guarding Against Replay Attacks:** Previously captured authentic packets cannot be replayed because the receiver burns each authenticated pad line immediately after verification (`RMN-164`), and older captures fail fast against the timestamp and lookback filters before disk access.
* **Guarding Against Delayed-Message (Hold-and-Release) Attacks:** E.g. If a person say's "Yes, I agree." in one part of a conversation, but an attacker 'holds' that packet in order to 'release' it at a later time (where it has a different contextual meaning). Packets that are out of sequence, (e.g. because they are held back), should be blocked (packet dropped) by any of several guards: the circular 12-bit timestamp window (`±30` seconds, `RMN-32`); pruned permanently once they fall more than 8 packets behind (`RMN-33`); flagged as a broken chain (`✕`) if held past the 2-second delay escrow timeout.
* **Guarding Against Silent Packet Dropping and Selective Censorship:** There is a 'rolling hash' check kept and exchanged by sender and receiver, for checking that the remote-collaborator's message-history exactly matches what should be the exact local-user message history; any difference in this history of packets is identified in the TUI by the health-traffic-light at the top of that lane turning from a green to a red. Missing packets and history divergence between sender and receiver are surfaced via contiguous index tracking and the encrypted commutative Pearson rolling check-byte. A broken chain turns the lane traffic light red (`✕`) and stays red until both humans agree to a two-party reset handshake (`Esc -> [peer #]`). This 'chain sync' can be reset if both parties agree to do so (but not by a single party alone, e.g. to cover-up an issue); e.g. a packet might simply be lost due to various network issues. 
* **Guarding Against Out-of-Order Flood and Memory Exhaustion:** Network jitter is absorbed inside a fixed 8-slot, 2-second delay escrow (`RAMEN_ESCROW_CAPACITY = 8`); larger gaps or floods cannot grow memory unboundedly and immediately flag the lane as broken.

#### Network Spoofing and Denial-of-Service Attacks
* **Guarding Against Spoofed-Packet Pad-Exhaustion Denial of Service:** Because pad destruction is asymmetric—the receiver reads its pad line non-destructively and burns it *only* after Poly1305 authentication passes—an internet attacker sending forged packets cannot destroy or exhaust a receiver's One-Time Pad. Junk frames are also dropped before disk access on wrong length (`RMN-30`), unknown sender identifier (`RMN-31`), stale timestamp (`RMN-32`), and lookback violation (`RMN-33`).
* **Guarding Against Reply-Address Hijacking (Source-IP Spoofing):** Authenticated Endpoint Roaming updates a collaborator's active reply address strictly *after* Poly1305 verification succeeds, allowing legitimate IPv6 Privacy Extension address rotation while blocking unauthenticated spoofing.

#### Host, Filesystem, Terminal, and Implementation Attacks
* **Guarding Against Lingering Key Material and Crash-Induced Pad Reuse:** Used pad lines are zero-overwritten and flushed to disk (`sync_all`) before tail truncation, `<profile>/share/` is automatically zero-overwritten and deleted on boot before opening any socket, and crash recovery skips any trailing zeroed slot so a pad line is never reused after power loss. All-zero entropy blocks are also rejected during generation.
* **Guarding Against Terminal Escape-Sequence Injection and Visual Spoofing:** Three-boundary filtering (local keyboard/paste input, wire encode/decode `RMN-40`, vertical lane display, and display names) blocks C0 controls (`Escape`, `Bell`, `Tab`, `Backspace`, `Carriage Return`, `Line Feed`), `Delete`, 8-bit C1 terminal command introducers (`0x80..=0x9F`), Unicode bidirectional text-reversing overrides, and `Control`/`Alt` chords.
* **Guarding Against Symlink Redirection and Path Traversal:** Pad page files (`RMN-170`), `share/` cleanup (`RMN-171`), profile directory walking, and `ramen_error.log` (`RMN-308`) all reject symbolic links before opening or wiping files; `RamenAbsolutePath` rejects relative paths and `..` traversal components (`RMN-118`).
* **Guarding Against Configuration Shadowing and Parser Denial of Service:** The zero-heap `ramen.toml` scanner enforces a hard byte-scan ceiling (`RMN-137`) and scans to end-of-file to reject duplicate keys (`RMN-143`).
* **Guarding Against Information and Personal-Data Leakage in Production Errors:** Production-release binaries compile out `Debug`, `Display`, `eprintln!`, and panic text (silent panic hook), logging and displaying strictly 2-byte `RMN-<code>` codes with zero file paths, IP addresses, or message content.
* **Guarding Against Memory Corruption, Panics, and Value Tampering:** `#![forbid(unsafe_code)]`, strict Clippy bans on panicking operations and unchecked arithmetic, bounded loops/channels, and bitwise-complement integrity rechecks on validated custom types (`RMN-401` through `RMN-414`).


### Operational Boundaries (What Ramen Does Not Address)

* **Out-of-band pad handoff:** Anyone who can copy your `share/` pad files during transfer can decrypt future messages sent with that pad. Prefer direct physical handoff (such as a flash drive) or an already-trusted end-to-end encrypted transfer rather than an unencrypted third-party cloud drive.
* **Compromised endpoint:** If an attacker already has access to a participant's computer, terminal, or disk, they can read live messages or copy unused pads. (See 'Uma' for a more extensive, if unweildy, gpg-encrypted file-system.)
* **Some Network metadata:** Internet observers can still see IP addresses, UDP ports, timing, and volume of packets (Ramen does not anonymize routing or emit dummy cover traffic). (But individual packets are standard size, guarding against packet-size-metadata analysis.)
* **Flash and copy-on-write storage retention:** Zero-overwriting removes burned bytes from the filesystem, but solid-state drive wear-leveling and copy-on-write filesystems can retain old physical blocks until overwritten by the storage controller; full-disk encryption complements Ramen cleanly.

---

#### Other Details 

- **Fixed 118-byte frames and 128-byte pad lines:** Every datagram has a fixed wire length (`6 B` header + `96 B` One-Time Pad XOR-encrypted body + `16 B` RFC 8439 Poly1305 tag). Each 128-byte pad line supplies `96 B` of XOR keystream and a separate, single-use `32 B` Poly1305 key.
- **Asymmetric pad destruction:** The sender zero-overwrites and tail-truncates its send line *before* transmitting. The receiver reads its receive line non-destructively, verifies the Poly1305 tag in constant time first, and zero-overwrites/burns the line *only* after authentication succeeds. This blocks packet replay while preventing spoofed packets from exhausting a receiver's pad.
- **Bottom-Up page-files:** Each `page_NNN` file stores 256 lines in reverse slot order so sequential consumption zero-overwrites and truncates cleanly from the end of the file, avoiding per-line filesystem block bloat and skipping any partially burned tail slot safely after a power loss.
- **Fail-fast filtering and session integrity:** Incoming datagrams are filtered by exact length, known collaborator ID, a circular 12-bit timestamp window (`±30` seconds), and an 8-packet out-of-order lookback window before touching disk. An 8-slot, 2-second delay escrow reorders jittered packets cleanly, while a commutative Pearson rolling check-byte detects missing packets and requires a two-party reset handshake (`Esc -> [peer #]`) to clear a broken state.
- **Authenticated endpoint roaming:** A collaborator's active reply address is updated strictly *after* Poly1305 verification succeeds, supporting IPv6 Privacy Extensions without allowing unauthenticated spoofing.
- **Hardened Rust implementation:** `#![forbid(unsafe_code)]`, standard-library-only cryptographic and protocol core (`src/ramen_tunnel.rs`), zero-heap 2-byte `RMN-<code>` error paths in production-release builds (logging terse codes to `ramen_error.log` with no personal data), and (raw-terminal input-sanitizing) three-boundary filtering of terminal 'control characters' and Unicode bidirectional override characters.

---

### More About:
Ramen is a pilot project testing out the (at the time, 11/2026) new Google Gemini Neon model, largely as a Frankinshtein combination of these existing code bases and convensions, with some new updates (such as 'Bottom-Up OTP', conceived of and designed by me, not passive Gen-AI): 
- https://github.com/lineality/padnet_otp
- https://github.com/lineality/tunnels
- https://github.com/lineality/modes_and_case_handling
And less directly more, including:
- https://github.com/lineality/nibble_script_optimized_char_encoding
- https://github.com/lineality/uma_productivity_collaboration_tool
- https://github.com/lineality/ff_file_manager_minimal_rust
- https://github.com/lineality/lines_editor

---

# Appendix 1: ~Install
Here, 'install' loosely means being able to call Ramen by typing 'ramen' into your terminal (as you would call rip-grep, vim, or any 'installed' application). Focusing on linux/posix, there are various ways to do this. (And you can always use the binary-executible with ./{REAL-PATH-TO-RAMEN}) without 'installing,' or by simply using cargo run in the cloned git repo.)

Note: To keep your paths organized, you may want to 'install' first before you try to set up a team-network. Once 'installed' you can swap in an out debug or production-release binaries, including updated and customized binaries. 

#### Three Ways to 'Install'
1. Local/Bin Method
2. Alias Method (my preferred method)
3. Cargo-Install Method


## 1. local/bin method
- compile or otherwise get a binary/executible
- place the ramen binary/executible in the ~user's ~local 'bin' directory

#### in linux:
```path
home/{YOUR_USER_NAME}/.local/bin
```
Then running 'ramen' in a terminal should work.


## 2. Alias Method
Put your executable-binary somewhere, and associate that path
with a callable keyword for your command line interface (CLI)
so that entering that keyword calls the executable (starts the program):

1. Make or get the binary executable and put it somewhere. For file organization you can create a directory just for your Romen files e.g.
```path
/home/YOURCOMPUTERNAME/ramen_files/ramen
```

(Or you could simply point to the target/ in your cloned github)
```path
/home/YOURCOMPUTERNAME/code/ramen/target/release-performance/ramen
```

2. Open the bash shell configuration file in a text editor. The configuration file is usually located at ~/.bashrc or ~/.bash_profile. (use whatever editor: vim, nano, hx (helix), gedit, zed, teehee, etc.)
```sh
hx ~/.bashrc
```
(or in some posix systems it may be called 'bash_profile')

3. Add an "alias" for your executable at the end of your bash file. Replace /path/to/your_executable with the path of your executable. And replace "your_keyword" with whatever you want to call Ramen by typing into your terminal. Add this line (with your details put in). Note: There are a few different ways to express the path.
```text
alias your_keyword='/path/to/your_executable'
```
e.g. add:
```text
alias ramen='/home/COMPUTERNAME/ramen_tunnel/ramen'
```

4. Save and close the text editor.
- If you used nano, you can do this by pressing: Ctrl x s (control key, x key, s key)
- If you use Helix(hx), Vim(vi), or Lines: 'i' to type, then esc for normal mode, then :wq to write and quit

5. Reload the bash-shell configuration file, and maybe open a new terminal, to apply and use the changes.
```sh
source ~/.bashrc
```
(or source ~/.bash_profile)

Now you should be able to call Ramen by typing 'ramen' (or whatever you choose) into a terminal.

Then running 'ramen' in a terminal should work.


## 3. "cargo install" method (may take experimentation with your OS and hardware)
1. clone
```bash
git clone https://github.com/lineality/ramen.git
```
- or ssh
```bash
git clone git@github.com:lineality/ramen.git
```

2. go to:
- /...YOURSTUFF.../ramen
```bash
cd ramen
```


#### Install binary to /usr/local instead of ~/.cargo
- 'root' here means picking a save-location, not "root" permission

3. run in terminal (type these literally as they are here)
e.g. Fedora(rpm) / Ubuntu (Linux)
```
cargo install --path . --root ~/.local
```


Then running 'ramen' in a terminal should work.
