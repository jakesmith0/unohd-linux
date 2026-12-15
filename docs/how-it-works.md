# How it works, and the quirks that matter

Most USB DVB sticks are a demodulator and a tuner behind a simple USB bridge,
and a Linux driver pokes registers over control transfers. The WinTV-UnoHD is
not that. It is a **Common Interface module** — the same class of thing as a
CAM you would slot into a TV — with a DVB-T/T2 front end behind it, and the
front end is only reachable by talking **EN 50221** to the CI module.

That single fact explains almost every unusual thing in this driver.

## Architecture

```mermaid
flowchart TB
    subgraph host["Linux host"]
        app["dvbv5-zap / TVHeadend / VLC"]
        core["dvb_core<br/>frontend0 · demux0 · dvr0"]
        drv["unohd_dvb"]
        app --> core --> drv
    end

    subgraph stick["WinTV-UnoHD — USB 29df:0280"]
        subgraph if0["Interface 0 — CI Command"]
            ep1["EP 0x01 OUT (int)"]
            ep82["EP 0x82 IN (int)"]
        end
        subgraph if1["Interface 1 — CI Media"]
            ep3["EP 0x03 OUT (bulk)"]
            ep84["EP 0x84 IN (bulk)"]
        end
        sm["SMiT SM1670<br/>CI controller + EN 50221 stack"]
        avl["Availink AVL6762<br/>DVB-T/T2 demodulator"]
        mxl["MaxLinear MxL608<br/>tuner"]
    end

    drv <-->|"bare EN 50221 SPDUs"| if0
    drv <-->|"MPEG-TS"| if1
    if0 --- sm
    if1 --- sm
    sm --> avl --> mxl
    mxl -.->|"RF in"| ant(["aerial"])

    style drv fill:#2d6a4f,color:#fff
    style sm fill:#1d3557,color:#fff
```

The driver's job is to be a **CI host**: bring the session layer up, answer the
module's resource requests, and then send tuner commands as SMiT private TLVs
inside a CI+ SAS channel. Tuning a mux is a message exchange with a small
computer, not a register write.

## The wire model

EN 50221 normally has a link layer and a transport layer under the session
layer. Here there are neither. The USB interrupt endpoints carry **bare
SPDUs**, one per transfer:

```
host   -> device : interrupt OUT, EP 0x01   (ZLP if length % 512 == 0)
device -> host   : interrupt IN,  EP 0x82
```

The USB endpoints already provide the framing and reliability that the link
and transport layers exist to provide, so the vendor simply left them out.

Above that it is ordinary EN 50221: `open_session_request` / `open_session_
response`, then APDUs. The module opens Resource Manager, Application
Information, Date/Time, its own private resource `0x00961001`, and one more
that matters a great deal (below). The host completes a **CI+ SAS** handshake
against application id `SMiTZBJL`, and tuner commands ride inside
`sas_async_msg`.

## Quirk 1 — the content-protection resource must be refused

This is the one that mattered most, and it cost the most time to find.

The module also opens a session on its private **content-protection** resource
`0xFCC00011`. While that exchange is outstanding, the module's application
**accepts every tuner command and silently discards it**. Tune, get-status,
get-lock — all acknowledged, all ignored. No error, no timeout, nothing to
suggest the commands were even unwelcome.

The fix is to refuse the resource: answer its `open_session_request` with
status `0xF0` (*resource not found*) and leave it out of `profile_reply`. The
module then falls back and answers every command immediately.

```
open_session_request  0xFCC00011  ->  open_session_response  0xF0
```

To be explicit about what this is and is not: `0xFCC00011` is CI+ content
protection, which requires a real device certificate the driver does not have
and does not attempt to obtain. Declining it means the driver is **not** a
content-protection-capable host, so it receives **free-to-air broadcasts
only**. Nothing here descrambles, circumvents or weakens any protection — it
declines to participate, which is the honest answer for a free-to-air driver
and happens also to be the one that makes the tuner respond.

## Quirk 2 — claim the media interface *first*

Interface 1 carries the transport stream on bulk endpoint `0x84`. If you claim
it *after* bringing the session layer up, it delivers **zero bytes, for ever** —
with no error anywhere.

Claim interface 1 before EN 50221 bring-up, `clear_halt()` endpoint `0x84`, and
the stream flows. There is no start-of-stream command; the vendor protocol has
no such tag. The stream simply follows a successful tune.

## Quirk 3 — DVB-T2 needs a real PLP id

For DVB-T2, `0xFFFF` is not "any PLP". Send it and the demodulator reports a
*perfect* lock — full strength, quality 100, `nplp=1`, `plp[0]=0` — and emits
no transport stream at all. Send the actual PLP id and the same mux streams at
full rate.

So the driver never sends it. An application that leaves `DTV_STREAM_ID` unset
passes `NO_STREAM_ID_FILTER`, and the driver turns that into PLP 0; an id above
255 cannot be a PLP and is refused with `-EINVAL` rather than truncated. Only
PLP 0 has been tested, and whether the PLP bytes are one 16-bit field, and in
which order, is still unknown.

A lock with no data is the confusing failure mode here, and this is the usual
cause.

## Quirk 4 — `SET_INTERFACE` wedges the device

The stick rejects `SET_INTERFACE`, and issuing it wedges **both** endpoints
until the device is reset. Each interface has exactly one altsetting, so there
is never a reason to send it. The driver does not.

## Quirk 5 — the device needs a reset before it will talk

A freshly enumerated stick does not re-announce its CI sessions to a new host
stack. The driver issues one `usb_reset_device()` on probe so the module starts
its announcement sequence from the top, then skips the reset on the probe that
follows re-enumeration.

That "have I just reset this one?" state is **per device**, keyed by bus number
and port path. Keeping it in a single global slot works with one stick and
livelocks with two: probe(A) records A and resets it, probe(B) overwrites the
slot and resets B, A re-enumerates, the slot still says B, so A is reset
again — for ever.

## Quirk 6 — adapter numbers are not stable

DVB adapter numbers are assigned in probe order. With two sticks, which one
becomes `adapter3` and which `adapter4` depends on enumeration order and
changes across reloads. Use the udev rule in `udev/` if you need stable names.

## Quirk 7 — it goes to sleep if you ignore it

The module stops servicing its session entirely after a few minutes in which
the host sends it no commands. It does not report an error — it simply stops
answering, at the session layer, so a tune and a status read both time out and
nothing at all arrives on the interrupt endpoint. Only a USB reset and a fresh
session announcement bring it back; reopening `frontend0` does not.

Measured on this hardware: 120 s of silence was safe, 240 s was not.

The obvious explanation turned out to be wrong. EN 50221 §8.5.4 lets a module
ask the host to repeat `date_time` unprompted every `response_interval`
seconds, and this driver originally answered `date_time_enq` only when asked —
a tidy story. Instrumenting the field showed the module asks for an interval of
zero. Whatever watchdog it runs, it is not that one.

The driver sends a `GSTA` status read once a minute when nothing else has gone
out. It is the same read a tuned adapter makes constantly, so a streaming
adapter adds no traffic at all.

## Quirks 8–10 — seen on one Freenet TV stick (DE)

These three were measured on a single stick bought as the German Freenet TV
stick: USB product string `USBDONGLE`, `bcdDevice` 1.00, on Linux 7.2.15 with
German DVB-T2. The `lsusb` example in the README shows `SMIT CI Device`; the
stick in issue #1 also says `USBDONGLE`, so the product string does not by
itself tell the variants apart. One stick is not a pattern, which is why they
stand apart here rather than being folded into the numbered quirks above.

### Quirk 8 — nothing answers until the first tune

**Measured.** Across four sessions the host sent nothing but status reads after
the SAS handshake — the first one between 3 s and two minutes after
registration. All of them ran into the driver's 2 s timeout but one, which was
answered after 462 ms. In the next session the first command was a tune, and
from then on status reads came back, typically in 160–200 ms, for the 56
minutes until the stick was unplugged.

A freshly plugged stick that is only polled therefore looks dead: every
`FE_READ_STATUS` times out.

**Unknown:** whether the module is waiting for the tune specifically, or for any
command, and whether the driver's keepalive would be answered on a never-tuned
stick. The idle soak in the write-up used sticks that had already been tuned.

### Quirk 9 — after the lock, the previous mux keeps coming

**Measured.** Six retunes in a row, each followed by five PAT reads. Lock was
reported after 0.8–1.1 s. At +2.6 s, three of the six still delivered the PAT
of the mux tuned before; from the second read on (4.2–4.6 s), all six carried
the new one. In two further runs, each the first read after a channel scan, the
old PAT was still the only one in a window that ended six to eight seconds
after the tune; the next tune was fine.

A scanner that waits for `FE_HAS_LOCK` and then reads tables may be reading the
previous channel. On this stick one such run attributed most muxes' services to
the channel tuned before them, and dumps taken the same way hold the PAT and
SDT of one mux and no PMT at all. Waiting 4 s after the lock fixed both.

**Unknown:** whether the demodulator or the CI module holds the old stream, and
whether the time is fixed or depends on the mux.

### Quirk 10 — after a real system sleep, every command waits for a timeout

**Measured with a `dyndbg` trace, after a sleep of 6 min 48 s and again after
one of 11 h, with the same result both times.**

After the 11 h sleep no program was running, so the driver's keepalive is the
only traffic. Every reply comes 40.0 s after its command:

```
19:58:01 -> status read    <- status lock=1 strength=98 quality=100
                           (S3 from 19:58:55 to 07:07:48)
07:08:49 -> status read
07:09:29 <- status lock=0 strength=0 quality=0
07:09:55 -> status read
07:10:35 <- status lock=0 strength=0 quality=0
```

Eleven keepalives that morning, each answered 40.0 s after it was sent, where
before the sleep the same read took 0.2 s. A status read sent while another is
still being answered gets its reply 40 s after the first one comes back:
commands are served one at a time.

A tune takes 80 s and ends in a failure code. After the 6 min 48 s sleep, the
first tune 16 s after resume:

```
19:03:51.03 tune 482 MHz
19:03:56.88 status read
19:03:58.93 tune 482 MHz
19:04:05.08 status read
19:04:07.12 tune 482 MHz
19:05:11.78 <- tuner_lock result=33554432            80.75 s after the first tune
19:06:31.79 <- tuner_lock result=33554432            80.02 s later
19:07:11.81 <- status lock=0 strength=0 quality=0    40.02 s later
19:08:31.83 <- tuner_lock result=33554432            80.02 s later
```

No transport stream arrives. Before the sleep, that tune had been answered in
0.8 s with `result=0`. A single tune sent after the 11 h sleep, with nothing
else pending, was answered the same way: 80.02 s after the module came free,
with `result=33554432`.

On resume the kernel reset `usb 1-6` and `usb 1-7` but not the stick, so
`unohd_resume()` ran and the driver kept its session — and the session is
intact: the replies come back on it. So this is not Quirk 7. The CI controller
still answers; what takes 40 s or 80 s is whatever it does to carry out a
status read or a tune. That it is the demodulator which no longer responds is
my reading, not something the trace shows.

From the frontend's side this is invisible except as silence: every command
runs into the driver's 2 s or 5 s timeout, no lock is ever reported, and three
queued tunes keep the module busy for minutes.

**Recovery.** Replugging restores it, measured. So does `unbind`/`bind` of the
interface: after the 11 h sleep the stick had been like this for 37 minutes,
and after `bind` the driver reset it as at a replug, the session came up, and
the first tune locked in 0.84 s.

**The LED.** With the driver attached it blinks red at about 2 Hz. After both
resumes it was green, and turned red again 1½ min after the short sleep and
7½ min after the long one, with the stick still not receiving.

**Unknown:** what the module waits for, and what `33554432` means. 17 s of S3
did not do it: the stick answered normally afterwards.

## Lifecycle: the last close of `frontend0` frees the driver's state

`dvb_register_frontend()` deliberately leaves the frontend's reference count at
two, and every `open()` of `frontend0` adds another. `dvb_frontend_detach()`
does **not** wait for the application to close the device. So a disconnect
while something holds `frontend0` open drops the count to one, not zero — and
if the driver frees its state there, the eventual `close()` walks freed memory
inside `dvb_frontend_release()`.

The driver's state therefore lives until `dvb_core` drops its last frontend
reference, and `dvb_core` frees it through the frontend's `ops.release` hook.
That is either at disconnect, when nothing has `frontend0` open, or at the
application's final `close()` afterwards. The hook is set only once
registration has succeeded, so a failed probe still unwinds and frees
normally. `probe` holds a reference on the USB device for the same reason:
`dvb_core` still reaches `fe->dvb->device` from the release path.

There is one catch. The hook was designed for separately built demodulator
modules. With `CONFIG_MEDIA_ATTACH=y`, `dvb_frontend_invoke_release()` follows
it with `dvb_detach()`, which drops a reference on the module the hook lives
in: the reference that `dvb_attach()` would have taken. Nothing attached this
driver, so the hook takes that reference itself just before it is dropped.
The module cannot unload while the hook runs. On a close, the open device node
pins it (`dvbdev` sets `fops->owner` to the adapter's module); at disconnect,
the USB core is still inside the driver.

v0.1.0 did this differently. It checked the frontend's reference count at
disconnect and parked the state on a list drained at module unload, which
worked but read `dvb_core` internals and held the memory until unload. The
crash that found the problem is described in [`write-up.md`](write-up.md).
