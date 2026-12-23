# Dogness Pet Feeder — MCU UART Protocol Reference

> **Status.** Reconstructed by static analysis of the stock firmware and validated
> in practice by `catd`, which speaks this protocol to the MCU. Confidence tags:
> **HIGH** = observed wire bytes; **MEDIUM** = inferred from firmware log strings /
> structure; **LOW** = informed guess. Frames that aren't fully decoded are flagged
> inline.

STC15W408AS MCU ↔ Hi3518E SoC, binary serial, **115200 8N1**, no flow control, on
UART2 (`/dev/ttyAMA2` on OpenIPC; `/dev/ttyS0` = `ttyAMA1` on the stock kernel).
The MCU owns the feed + shoot motors; the SoC has **no direct GPIO path to
feeding**, so every feed goes over this link. `catd` is the reference
implementation of everything below.

---

## 1. Architecture

```
 Cloud (MQTT voice/<dev>, P2P)
        │
        ▼
   SoC firmware ──(builds FF FF … frames)──►  UART2  ──►  STC15W408AS MCU
        ▲                                                  - drives feed + shoot motors
        └───────────(FF FF … framed replies)──────────────  - reports a per-feed result
```

On the stock firmware the cloud paths (phone app, Alexa-over-MQTT, P2P) land in the
SoC, which serializes feed / schedule / time commands to the MCU and parses its
framed replies. The cloud/Alexa bridge reaches the encoder through shared memory,
not the UART directly (§6). `catd` replaces the entire SoC-side role.

---

## 2. Serial Port Configuration

| Parameter | Value |
|---|---|
| Baud | **115200** |
| Data / parity / stop | 8 / none / 1 |
| Flow control | none (`IGNPAR`, `VMIN=0`, `VTIME=5`) |

Build the termios from zero, as the stock firmware does. Starting from the tty's defaults leaves `ICRNL` on, which turns every `0x0D` byte from the MCU into `0x0A` (the version command, hour or minute 13).

No init handshake is sent — the MCU emits its version banner unsolicited shortly
after the port opens.

**Open glitch:** opening the port makes the MCU latch a `0xFF` framing error, so keep the fd open persistently.

**The MCU can stop hearing commands.** On 2026-12-22 it ignored about 1300 4-byte version queries over 11 hours while still running. A 5-byte frame got no reply either, but the next query was answered. Before a command that matters, send a 5-byte query (§4.7), wait for its reply, and repeat the query if none comes. The likely cause is lost framing in the MCU's receiver; that is not proven.

---

## 3. Frame Format

```
┌────────┬──────────┬─────────┬──────────────────────────┐
│  SOF   │ CMD/LEN  │ PAYLOAD │ TERMINATOR (some frames) │
│ FF FF  │  varies  │ N bytes │       0x0A               │
└────────┴──────────┴─────────┴──────────────────────────┘
```

- **SOF** is `FF FF` (both ends use it to resync after noise); some MCU response
  frames use a `FF FC` variant (see §5.1).
- Length / opcode bytes vary per command; there is **no universal length field and
  no checksum**. The `0x0A` (`'\n'`) trailer on some frames is a literal stop byte.
- The receive buffer is capped at **24 bytes**; a length byte > 24 drops the frame.

---

## 4. SoC → MCU (TX)

### 4.1 Manual feed — 14 bytes — **HIGH**

Trigger: "feed now" in the app, or an MQTT `manualfeedreq`.

```
Offset  Hex   Meaning
─────────────────────────────────────────
  0     FF    SOF byte 0
  1     FF    SOF byte 1
  2     01    Command class: 0x01 = manual feed
  3     0A    Fixed (10)
  4     3A    Manual-feed marker (':')
  5     09    Fixed
  6     03    Fixed
  7     0E    Total length = 14
  8     0B    Sub-opcode (11)
  9     WW    Weight (uint8, 0–255)
 10–12  00    Reserved / padding
 13     0A    Terminator '\n'
```

Example (weight = 1): `FF FF 01 0A 3A 09 03 0E 0B 01 00 00 00 0A`

### 4.2 Scheduled / auto feed — 14 bytes — **HIGH**

One packet per meal slot. The feed repeats daily until the slot is overwritten or disabled.

```
Offset  Hex/Var   Meaning
──────────────────────────────────────────────
  0–1   FF FF     SOF
  2     01        Command class: 0x01 (same class as manual)
  3     0A        Payload length (10)
  4–6   A5 A7 7F  Auto-feed marker (vs 3A 09 03 for manual)
  7     HH        Hour (0–23)
  8     MM        Minute (0–59)
  9     WL        Weight low byte (portions × 10)
 10     WH        Weight high byte
 11     11        0x11 = enabled, 0x10 = disabled (stock's encoder only writes 0x11)
 12     SS        Slot (1–6)
 13     AA        Sound-clip index (0 = silent)
```

Example, slot 1 at 23:30, 2 portions: `FF FF 01 0A A5 A7 7F 17 1E 14 00 11 01 00`. There is no trailing `0x0A`. The field order comes from the stock call site (`pthread_main:0xf5e8`), and the MCU echoes the same 10 bytes in the feed result.

### 4.3 Time sync — 10 bytes — **HIGH**

`FF FF 06 06 <year-1960> <month> <day> <hour> <minute> <second>`

Stock writes the clock only when it is more than 5 s off, and not within 120 s of an enabled feed.

### 4.4 Boot re-feed replay — **HIGH**

On boot (when `/tmp/system_start` exists) the firmware replays the most recent feed
using the same manual-feed frame as §4.1.

### 4.5 ASCII-hex channel — 24 bytes — **HIGH (exists), contents undecoded**

A separate transport: the SoC sends exactly 24 raw bytes built from a 48-character
hex string. Rodata strings nearby (`"send time:"`, `"%s app--> %s"`) suggest an
ASCII-hex time-sync and a generic app command. **Not fully decoded:** the actual
command bytes carried over this channel aren't captured.

### 4.6 Raw passthrough — variable — **LOW**

P2P case `'w'` writes an arbitrary payload straight to the UART. Likely for
GPS-equipped board variants; not exercised on `DOGNESS_PETS_V200_BREAD_DEVICE`.

### 4.7 Queries — 5 bytes — **HIGH**

`FF FF <cmd> 01 00`, all built by one stock helper (`0xc5fc`): `0x09` get time, `0x0D` get version, `0x0F` motor test. The MCU normally answers a 4-byte form with length 0 too, but see §2.

---

## 5. MCU → SoC (RX)

### 5.1 Feed complete (feed result) — `cmd=0x07` / `0x15` — **HIGH**

`cmd=0x07` (normal) and `cmd=0x15` (IR food-present) are the **same 10-byte frame**;
the stock firmware routes both through one handler (`pthread_main:0xdb6c`) and reports a
*manual* feed's completion as `0x15`, so decode them together. Layout recovered from the
`ldrb` instructions and confirmed byte-for-byte against the captures below:

| Off | Bytes | Field | Meaning |
|---|---|---|---|
| 0–4 | 5 | — | echo of the command: `3A 09 03 0E 0B` manual, `A5 A7 7F HH MM` scheduled (older captures show zeros) |
| **5–6** | **2 (LE)** | **`weight`** | commanded/echoed amount in MCU units = `portions × 10`; live `0a 00` = 10 = 1 portion |
| 7 | 1 | `status` | packed: `>>4` = feed_type, `& 0x0E` = slot/`mem_id`, bit0 = valid marker; live `0x21`. **Not a weight.** |
| 8 | 1 | slot | schedule slot for a scheduled feed, 0 for manual |
| 9 | 1 | `audio_index` | echoed sound-clip index (0 = silent) |

`weight = payload[5] | (payload[6] << 8)`. **There is no load cell** — `weight` is the
commanded amount, not a measurement. `portions = weight / 10`.

> An earlier draft mapped this frame as `mem_id, feed_type, valid, weight(LE16),
> audio_index, motor_flags` and read the weight from `payload[7]`. That was wrong:
> `payload[7]` (`0x21`) is a packed status byte, and the strings that draft cited
> (`y:%d %d %d %d %d %d`, `22 recive mem id…`) are actually the clock dump and the
> outbound shm-command dump, not the feed result.

Stock also accepts two other completions (neither captured on the wire yet):

- `FF FC 01 …`, same payload. The second SOF byte decides: `FF FF 01` is only the command ack.
- Any of these with a payload under 10 bytes, taken as 1 portion, type 1, no sound.

Concrete frames seen on the wire (feed-complete uses a `FF FC` SOF variant):

| Frame | Meaning |
|---|---|
| `FF FF 01 01 00` | Feed ACK (motor started) |
| `FF FC 07 0A 00 00 00 00 00 0A 00 21 00 00` | Feed complete — normal (food present) |
| `FF FC 15 0A 00 00 00 00 00 0A 00 21 00 00` | Feed complete — IR-beam / food-present sensor |
| `FF FC 05 01 04` | Feed blocked (chute jammed mid-feed) |
| `FF FF 11 01 01` | Chute blocked / invalid feed request |
| `FF FF 11 01 00` | Chute unblocked |

### 5.2 Version banner — ASCII — **HIGH (exists)**

`FF FF 0D <len> <ASCII>`, sent in reply to the version query (§4.7). This unit reports `S-LY-A06.1.6`. Stock saves it to `/tmp/micro_verson.txt` (firmware typo, "verson").

### 5.3 Time-sync ACK — **LOW**

Stock expects `FF FC 06 01 55` after a clock write and asks for the time (§4.7) if the payload is anything else. A time reply is `cmd=0x09`, or `0x06` with a 6-byte payload, in the §4.3 field order.

### 5.4 Error frame — **LOW**

Seen on a malformed frame (length byte > 24, or framing bytes don't match).

### 5.5 Async feed error (`cmd = 0x05`) — **observed**

Unsolicited frame the MCU sends when a feed cycle fails partway, *in lieu of* a
feed-complete frame. `payload[0]` is an error code; `catd` treats it as terminal
(clears the pending feed, publishes `feed/status=error`). Observed: code `0x04` on
a low / obstructed hopper. **Not fully decoded:** whether the code distinguishes
food-low from motor-stall — one raw capture per condition would build the table.

---

## 6. Cloud → MCU command mapping (shm bridge)

On the stock firmware the cloud/Alexa bridge does **not** touch the UART; it posts
commands into a SysV shared-memory segment (`key 0xea`, six `uint32`):
`[support_flag, command_id, param1, param2, hour, min]`, where `command_id` is
1 = shoot/photo, 2 = manual feed, 3 = auto feed, 4 = PTZ move. The SoC's UART
encoder consumes that and emits the §4 frames.

| MQTT cmd | Topic | shm payload |
|---|---|---|
| `manualfeedreq` | `voice/manualfeedreq/<dev>` | `[1, 2, weight, audio_idx, 0, 0]` |
| `autofeedreq` | `voice/autofeedreq/<dev>` | `[1, 3, weight, audio_idx, HH, MM]` |
| `shootreq` | `voice/<dev>` | `[1, 1, weight, audio_idx, 0, 0]` |
| `movereq` | `voice/<dev>` | `[1, 4, direction, 0, 0, 0]` |

---

## 7. P2P → UART triggers

The stock SoC dispatches P2P commands on a single ASCII letter; only two reach the
UART: `'u'` (feed → manual-feed frame, §4.1) and `'w'` (raw passthrough, §4.6).
Everything else is internal and never touches the MCU.

---

## 8. Quick reference — wire bytes

```
TX MANUAL FEED (14B):  FF FF 01 0A 3A 09 03 0E 0B <weight> 00 00 00 0A
TX AUTO FEED   (14B):  FF FF 01 0A A5 A7 7F <hh> <mm> <wt_lo> <wt_hi> 11 <slot> <audio>
TX TIME SYNC   (10B):  FF FF 06 06 <yr-1960> <mon> <day> <hh> <mm> <ss>
TX QUERY        (5B):  FF FF <09 time | 0D version | 0F motor test> 01 00
RX FEED COMPLETE:      FF FC 07/15 0A  p0..p4  <wt_lo> <wt_hi>  <status>  p8  <audio_idx>
                       weight = p5 | (p6<<8)  (portions = weight/10); p7 = >>4 type, &0x0E slot
RX VERSION:            FF FF 0D <len> <ASCII version>
RX FEED ERROR:         FF FF … cmd 0x05, payload[0] = error code
```
