# Runbook — live test with 2 iPhones + MacBook

Step-by-step for one test session using only **iPhone A**, **iPhone B** and the **MacBook** (server).
Responder 2 (1003) stays unregistered; the queues skip it, so every category rings iPhone B.
Background, the full test catalogue and troubleshooting: [`testing-guide.md`](testing-guide.md).

Passwords/PINs are not in this file: read them on the VM from `/etc/asterisk/pjsip.conf` (`[1001]`, `[1002]` auth sections)
and `/etc/asterisk/voicemail.conf`.

| Device | Role | Extension | Network |
| --- | --- | --- | --- |
| iPhone A | Hotspot + resident caller (Linphone, later Safari) | 1001 (Safari page = 1004) | hosts the hotspot (`172.20.10.1`) |
| iPhone B | Responder 1 | 1002 | joins A's hotspot |
| MacBook | Runs the UTM VM `asterisklab` (Asterisk) | — | joins A's hotspot; VM bridged → `172.20.10.14` |

Time needed: ~15 min setup (first time ~30 min), ~45 min of tests.

---

## Phase 0 — before the day (one time)

- [ ] **Linphone** installed on both iPhones (App Store, "Linphone" by Belledonne Communications).
- [ ] **UTM network**: VM settings › Network › **Bridged (Advanced)**, interface **en0** (not *Shared Network*).
- [ ] Write down the 1001 / 1002 passwords and the voicemail PIN for 1002 (from the VM files above).
- [ ] For Test C only: AirDrop `/etc/asterisk/keys/ca/rootCA.pem` from the Mac to iPhone A → *Settings › Profile Downloaded* → **Install** →
      *Settings › General › About › Certificate Trust Settings* → enable the mkcert root CA.
      (Copy it out of the VM first, e.g. `scp edoaki@<VM-IP>:/etc/asterisk/keys/ca/rootCA.pem ~/Desktop/`, or use `~/labtest/rootCA.pem`.)

---

## Phase 1 — bring up the network and server

**1. iPhone A — hotspot**
- *Settings › Personal Hotspot* → **Allow Others to Join** on, **Maximize Compatibility** on.
- *Settings › Cellular › Cellular Data Options › Data Mode* → **Low Data Mode**.
- *Settings › Display & Brightness › Auto-Lock* → **Never** (for the session; set it back afterwards).

**2. MacBook**
- Wi-Fi menu → join **iPhone A**'s hotspot.
- Pause anything that downloads (macOS updates, iCloud sync), since that uses mobile data.
- Start the VM in UTM and log in.

**3. VM — check IP and Asterisk**
```bash
ip -4 addr show enp0s1                                   # expect inet 172.20.10.14/28
pgrep -a asterisk                                        # Asterisk must be running
sudo asterisk -rx "core show settings" | grep -i entity  # ea:0f:ea:59:ee:fe
```
- IP is `192.168.64.x` → UTM is not bridged (Phase 0).
- IP is another `172.20.10.x` → use that IP everywhere below. The web page (Test C) also needs a new certificate for it.
- Asterisk not running → `sudo systemctl stop asterisk && sudo systemctl start asterisk && pgrep -a asterisk`

**4. MacBook — open the live monitor** (Safari on the Mac, not the VM):
`https://172.20.10.14:8089/static/barangay/monitor.html`
Keep it visible during all tests: it shows registrations, the live call step, category, GPS and audio quality.

---

## Phase 2 — register both phones

**5. iPhone B — join the hotspot**: *Settings › Wi-Fi* → iPhone A.

**6. Linphone account (both phones)**. On first launch: *Use SIP account* / *Third-party SIP account*
(on an existing install: *Settings › Accounts › Add*):

| Field | iPhone A | iPhone B |
| --- | --- | --- |
| Username | `1001` | `1002` |
| Password | from pjsip.conf | from pjsip.conf |
| Domain | `172.20.10.14` | `172.20.10.14` |
| Transport | **UDP** | **UDP** |
| Display name (optional) | Resident | Barangay Hall |

**7. Linphone settings (both phones)**
- *Settings › Audio › Codecs*: **PCMU** and **PCMA** on (others may stay on).
- *Settings › Call* (or *Advanced*): **Media encryption = None**.
- Allow **Microphone** and **Notifications** when iOS asks.

**8. Check registration (VM)**
```bash
sudo asterisk -rx "pjsip show contacts"    # 1001 and 1002 → Avail, IPs 172.20.10.x
sudo asterisk -rx "queue show q-fire"      # PJSIP/1002 not "Unavailable"
```
The monitor should show 1001 and 1002 as registered.
Not registered → `sudo tcpdump -ni enp0s1 port 5060` and retry on the phone. No packets = network problem, not Asterisk.

> Keep Linphone **open on screen on both phones** for every test. iOS sleeps it in the background, and then 1002 goes `Unavailable` and the queue can't ring it.

---

## Phase 3 — record the missing menu prompt (Day 4 gap)

**9. iPhone A dials `7102`**: it answers, waits 1 s, beeps. Say the menu clearly, for example:
> "Pindota ang **usa** para sa sunog. Pindota ang **duha** para sa medikal. Pindota ang **tulo** para sa kalinaw ug kahusay."

Press **#** to stop. It plays the recording back. Not happy → dial 7102 again (it overwrites).

**10. Check (VM):** `ls -la /var/lib/asterisk/sounds/custom/` → `prompt-102.wav` exists (≈ 16 kB per second of speech).

---

## Phase 4 — tests

Note the time before each test. During the test, watch the monitor (or ask Claude to watch the logs).
**Result** column: ✅ / ❌ + a short note (sound quality, delays).

### Test A — basic calls

| # | Do | Expected | Result |
| --- | --- | --- | --- |
| A1 | A dials **600** | "echo test" prompt, you hear your own voice | |
| A2 | A dials **1002**, B answers | both hear each other clearly; hang up from either side | |
| A3 | A dials **1002**, B **does not answer** | after 20 s → B's voicemail; A leaves a 5 s message | |
| A4 | B dials **\*97**, enters PIN | hears A3's message | |
| A5 | B dials **1001**, A answers | reverse direction works | |

### Test B — hotline IVR (Day 4)

| # | Do | Expected | Result |
| --- | --- | --- | --- |
| B1 | A dials **8000** | consent notice (101) → **menu (102)** | |
| B2 | press **1** | "connecting" (103) → **B rings** → answer → talk → hang up. Monitor shows category *fire* | |
| B3 | A dials 8000, press **2** | B rings (q-medical); answer. Category *medical* | |
| B4 | A dials 8000, press **3** | B rings (q-peace); answer. Category *peace* | |
| B5 | A dials 8000, press **9** | "invalid" → menu repeats → then press 1 | |
| B6 | A dials 8000, press **nothing** | menu repeats once → goes to *general* → B rings | |
| B7 | A dials 8000, press **1**, B **ignores** it (~75 s) | after ~60 s in the queue → prompt-104 → voicemail; leave a message | |
| B8 | B dials **\*97** | hears B7's message | |

After Test B, check (VM):
```bash
sudo tail -8 /var/log/asterisk/cdr-csv/Master.csv   # last field = category, before it = uniqueid
sudo grep -E 'CONNECT|ABANDON|EXITWITHTIMEOUT' /var/log/asterisk/queue_log | tail -8
sudo tail -8 /var/log/asterisk/qos.csv
ls -la /var/spool/asterisk/monitor/ | tail -8      # fire-/medical-/peace-/general-*.wav recordings
```

### Test C — web caller on iPhone A Safari (Day 5)

Needs the CA trusted on iPhone A (Phase 0). Close Linphone's call screen first.

| # | Do | Expected | Result |
| --- | --- | --- | --- |
| C1 | Safari → `https://172.20.10.14:8089/static/barangay/index.html` | page loads, **no certificate warning** | |
| C2 | tap **TAWAG**, allow Location + Microphone | *Getting location → Connecting → Ringing → Connected* | |
| C3 | tap **2** on the page keypad | B rings; answer → **audio both ways** | |
| C4 | look at the monitor | call shows category *medical* + GPS | |
| C5 | tap **TAPOS** | call ends on both sides | |
| C6 | TAWAG again, then lock iPhone A's screen during the call | call ends ~30 s later (`rtp_timeout`), line is freed | |

After Test C (VM):
```bash
sudo tail -3 /var/log/asterisk/locations.csv    # real GPS from iPhone A (not the 8.228000/124.245000 self-test value)
```
Connected but **no audio** → tell Claude; it'll capture a SIP trace (`pjsip set logger on`).

### Test D — call quality over the hotspot (Day 6)

Claude (or you) applies one network profile on the VM, then you make **one** call. netem on `enp0s1` delays or drops packets
going **from the VM to the phones** only.

| Profile | Command on VM |
| --- | --- |
| baseline | *(none)* |
| lan-good | `sudo tc qdisc add dev enp0s1 root netem delay 20ms 5ms` |
| congested | `sudo tc qdisc add dev enp0s1 root netem delay 100ms 30ms distribution normal loss 1%` |
| poor | `sudo tc qdisc add dev enp0s1 root netem delay 150ms 40ms distribution normal loss 5%` |
| bad | `sudo tc qdisc add dev enp0s1 root netem delay 300ms 60ms distribution normal loss 10%` |
| **after each** | `sudo tc qdisc del dev enp0s1 root` |

For each profile: A dials **8000** → **2** → B answers → **count 1 to 20 aloud** on each side → hang up.

| Profile | Menu key worked? | How it sounded on A | How it sounded on B | qos.csv uniqueid |
| --- | --- | --- | --- | --- |
| baseline | | | | |
| lan-good | | | | |
| congested | | | | |
| poor | | | | |
| bad | | | | |

⚠️ While a profile is active, the monitor and SSH are slow too. **Always run the `del` command** before the next profile and at the end.

---

## Phase 5 — wrap up

**11. Collect evidence (VM, inside `~/barangay-hotline`):**
```bash
D=$(date +%F)
sudo cp /var/log/asterisk/qos.csv        docs/evidence/qos-phones-$D.csv
sudo cp /var/log/asterisk/locations.csv  docs/evidence/locations-phones-$D.csv
sudo chown $USER docs/evidence/*-$D.csv
```
Take a screenshot of the monitor during a live call → `docs/evidence/monitor-phones-$D.png`.
Recordings stay on the VM (`/var/spool/asterisk/monitor/`); don't commit voice recordings to GitHub.

**12. Write results** into `docs/test-log.md` (new section with the date), using the Result columns above.

**13. Clean up**
- `sudo tc qdisc show dev enp0s1` → must show no `netem`.
- iPhone A: Auto-Lock back to normal; hotspot off.
- Update the progress list in `CLAUDE.md` / `README.md` (Day 4, 5, 6 → done if passed).
- `scripts/sync-from-etc.sh`, then commit and push.

---

## Quick reference

| Dial | Does |
| --- | --- |
| `8000` | Barangay hotline (consent → menu → queue → voicemail) |
| `600` | Echo test |
| `1001` / `1002` | Call the other phone directly (voicemail after 20 s) |
| `7XXX` | Record prompt `prompt-XXX` (e.g. 7102 = menu) |
| `*97` | Listen to your voicemail |

| Problem | First check |
| --- | --- |
| Linphone "registration failed" | Phone on the hotspot? VM IP = domain? `tcpdump -ni enp0s1 port 5060` |
| B doesn't ring from the hotline | Linphone open on B? `queue show` says `Unavailable`? |
| Silence after the consent notice | `prompt-102.wav` missing → step 9 |
| No audio in a call | Linphone codecs PCMU/PCMA on, encryption None |
| Safari certificate warning | CA not trusted (Phase 0) or VM IP changed |
| Everything stopped after an Asterisk restart | reopen Linphone on both phones / reload the web page |
