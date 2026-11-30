# Spike: can the TV serve the Phone Link page?

ADR 0008 says the TV serves the Phone Link page itself, with Roku's `roStreamSocket`. Nobody had tried that on a Roku. This spike is the smallest build that answers the question: can a phone on the same Wi-Fi open a page that the TV serves, and can the TV read what the phone sends back?

Branch: `spike/phone-link`. Don't merge it as it is.

## Result (2026-11-30): it works

Tested on the TCL 55R655 (wired, `eth1`), from a PC on the same network with curl:
- The Task listened on 8888 on the first try.
- `GET /` returned the 1.7 KB form (200).
- `/favicon.ico` returned 204.
- Three more `GET /` requests in a row each returned 200.
- `POST /` returned the "Sent to the TV" page, and the TV showed "Form 1" with the address and the key masked.

So a Roku TV accepts inbound connections to a sideloaded channel, and ADR 0008's approach holds.

Not tested yet:
- A phone browser (open question 2).
- An entry-level Roku on Wi-Fi.
- Reopening the screen to see whether 8888 is free again (open question 3).

Fixed after the test: `roSocketAddress.getAddress()` printed the sender's port as a negative number above 32767. The TV now builds `host:port` itself.

## What's built

- `components/util/PhoneLinkTask.xml` / `.bs`: a Task that listens on TCP port 8888. If that port won't open, it tries 8889, then 8890. It avoids 8060 (ECP), 8080 and 8085 (debug console). It serves a minimal HTTP/1.1, with one request per connection, and every response says `Connection: close`:
  - `GET /` serves the PhoneLink board's form ("Connect Radarr to Matinee": Radarr address and API key). The page is ASCII-only HTML of about 2 KB, with no scripts or outside files. Its colours come from the Viewer's Theme: the screen turns its `th()` tokens into CSS and passes them in.
  - `POST /` parses the `application/x-www-form-urlencoded` body (`address`, `apikey`), sets the Task's `received` field, and answers with a "Sent to the TV" page.
  - `GET /favicon.ico` returns 204. Any other path returns 404. A request over 16 KB returns 413.
  - It is non-blocking throughout, with one `roMessagePort` for the listener, every accepted connection and the `shutdown` field. Each connection buffers its own input until the head (`\r\n\r\n`) and the whole body (by `Content-Length`) have arrived, so a request that arrives in pieces still works. Long responses are sent in parts on `notifyWritable`. Connections that stay quiet for 15 s are closed, because phone browsers open spare connections that they never use.
- `components/screens/PhoneLinkScreen.xml` / `.bs`: starts the Task and shows the URL (`http://<tv-ip>:<port>/`), the TV's addresses from `roDeviceInfo.GetIPAddrs()`, and each form that arrives. The key shows as its first 4 and last 4 characters only. Back (or OK) closes the screen, which sets `shutdown` and closes every socket.
- Spike flag: `phoneLinkSpikeOn()` in `components/util/MenuHost.bs` adds **Phone Link (spike)** to the Profile Menu, and `MainScene` opens the screen for the `phoneLinkSpike` action.
- There's no QR code. Encoding one in BrightScript is a few hundred lines, and a QR image from an online service would send the TV's address out of the house. The TV shows the URL instead.
- There's no one-time code yet (see Open questions).

## How to test it

1. Deploy the branch: `npm run deploy`.
2. Run `npm run logs` in another terminal.
3. On the TV, open the Header menu, choose the profile button, then **Phone Link (spike)**. The screen shows something like `http://192.168.1.50:8888/`.
4. On a phone **on the same Wi-Fi** (turn off mobile data if it might take over), type that address into the browser exactly, including `http://` and the port. Some browsers try `https://` first: if the page doesn't load, check the address bar.
5. The phone should show "Connect Radarr to Matinee". Fill in both fields, for example `192.168.1.20:7878` and any test string as the key, then tap **Send to the TV**.
6. The phone shows "Sent to the TV". The TV shows "Form 1 from <phone ip>" with the address and the masked key.
7. Tap "Change what I sent", then send again. The TV should show Form 2. Also reload the page a few times and try a second phone or a laptop.
8. Press Back on the TV. Reloading the page on the phone should now fail. Open the screen again to check that the port can be reopened straight away. Look at the logs to see whether it fell back to 8889.

You can also test from a computer on the network, without a phone:

```
curl -v http://<tv-ip>:8888/
curl -v -d "address=192.168.1.20:7878&apikey=abcd1234efgh5678" http://<tv-ip>:8888/
```

### Log lines to look for

```
[Matinee] Phone Link: listening on http://192.168.1.50:8888/ (socket 123)
[Matinee] Phone Link: connection 124 from 192.168.1.77:53012
[Matinee] Phone Link: GET / -> 200 (2400 bytes) on 124
[Matinee] Phone Link: GET /favicon.ico -> 204 (...) on 125
[Matinee] Phone Link: received address=192.168.1.20:7878 apiKey=****5678 (16 chars)
[Matinee] Phone Link: POST / -> 200 (...) on 126
[Matinee] Phone Link: the TV shows form 1
[Matinee] Phone Link: connection 127 idle, closing
[Matinee] Phone Link: closed after 3 request(s)
```

These lines mean something went wrong: `setAddress failed`, `listen failed`, `couldn't listen on any of`, `accept failed`, `read error` or `send error`. Each one includes the socket's `status()` number.

## What the Roku docs say, and the risks

developer.roku.com refuses automated fetches, so the facts below come from Roku's interface descriptions in BrighterScript's bundled `roku-types` data (`node_modules/brighterscript/dist/roku-types/data.json`) and from code that already uses these interfaces.

- **Listening is supported.** Roku's own `roStreamSocket` documentation includes an echo-server example using `setAddress(port)`, `notifyReadable(true)`, `listen(4)` and `accept()` on a message port. Nothing in those docs limits listening sockets to published channels or blocks them for sideloaded ones. The rokucommunity `roku-test-automation` on-device component serves sideloaded channels this way, on port 50000 in a Task. AerioTV's `PhoneSetupTask` does the same job as Phone Link, a phone setup page served by the TV.
- **A firewall is not documented.** Roku doesn't say that Roku TVs filter inbound connections to channel ports. This spike is how we find out on the TCL. If the phone can't connect while `listening on` is in the log, check the router's client isolation (guest Wi-Fi, "AP isolation") before blaming the TV.
- **Setting a message port makes a socket asynchronous.** After that, `eOK()` means "no hard error" (EAGAIN or EWOULDBLOCK may still be pending). `receive()` returns the byte count, and 0 on a readable socket means the other side closed.
- **`accept()` returns invalid** when nothing is pending. Roku's docs say to use `status` to tell the cases apart.
- **`GetSendToAddress()`** on a newly accepted socket gives the phone's address, as Roku documents. It's only used for the log and the TV text.
- **Roku OS 13.0 stray events.** `roku-test-automation` notes "invalid roSocketEvent due to Roku OS 13.0 bug" and ignores them. This Task ignores events for unknown sockets, and treats a negative `receive()` with `eOK()` as "nothing yet".
- **Calling `accept()` from the debugger console** has been reported to hang and reboot the device. Don't step through `acceptAll()` in the debugger.
- **Socket IDs:** use `.ToStr()`, not `Str()`, because large IDs turn into scientific notation and stop matching.
- **Port reuse:** there's no SO_REUSEADDR. If the port is still held after the screen closes, the Task tries 8889 and 8890. Check the logs when reopening.
- **Certification:** the docs don't say whether a published channel may open a listening port. Check with Roku's certification requirements before shipping Phone Link to the Channel Store.
- **Closing after sending:** the Task closes each connection as soon as `send()` has taken every byte. `Close()` is documented as "an orderly close", so the last bytes should still arrive. If pages arrive cut off on the phone, this is the first suspect.

## Open questions

1. Does the TCL (and an entry-level Roku) accept inbound connections from a phone on the same Wi-Fi at all? This is the main question.
2. Does a phone's browser upgrade `http://<ip>:8888` to https or warn about it? iOS Safari and Chrome on Android should allow plain HTTP to a private IP, but "HTTPS-only mode" settings would block it.
3. Is the port free again immediately after Back, or does it need the fallback ports?
4. ADR 0008 asks for a one-time code in the URL (for example `/?c=4821`) so that another device on the network can't post values. That's easy to add on top: reject any `POST` whose code doesn't match. It isn't in the spike.
5. QR code: generate it on the TV (a small BrightScript QR encoder, versions 1 to 4 are enough for `http://192.168.1.50:8888/?c=1234`), or ship a short address only?
6. Pasted values with non-ASCII characters: the Task reads bytes as ASCII. That's fine for keys and addresses, but it would need UTF-8 handling for anything else.
