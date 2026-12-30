# Changelog

What has reached the app, newest first. · [Español](CHANGELOG.md)

## 1.0.5 — more accurate measurements

- Upload no longer reads low when the other device is slow.
- Packet loss is measured with many more samples. When it can't be measured, the test's details show "—"; they used to say "-1.0%".
- The bufferbloat grade no longer blames the network for the delay the phone itself adds: it may come out better than the ones you have saved.
- If the connection drops halfway, the test is cancelled and says so, instead of saving a false result.
- The "Wi-Fi link" card says that when the other device is on Wi-Fi too, you get half of that speed or less.

## 1.0.4 — Share Lanvio

- "Share Lanvio", in Settings > General: it sends a picture of what the app does and a ready-made message with the Google Play link, through WhatsApp, email or any app you pick. It goes out in English or Spanish, whichever you use in Lanvio.

## 1.0.3 — fixes

- If Android closed Lanvio in the background to free memory, the notification could keep saying "Server on" with nothing answering. The server now comes back by itself.
- If you swipe Lanvio away from recent apps and open it again, it finds the server that was still running. It used to say "Off" and, when started, stayed on "Starting…".
- "Stop" on the notification also works with the app closed.

## 1.0.2 — fix

- If Google Play updated itself while Lanvio stayed open in the background, buying Lanvio Pro and "Restore purchase" could get stuck until the app was restarted. Lanvio now reconnects to Google Play by itself and tells you if it doesn't answer.

## 1.0.1 — fixes

- When the phone switches networks, the server address and QR code update by themselves. The old address used to stay, so other devices couldn't connect.
- On Test, "Choose server" is now centered.
- Some History and server texts that showed in the other language now follow the app language, including the date in each test's detail.

## 1.0.0 — first public release

Your phone or tablet is the server, and you test from the browser of any device on your network, with nothing to install on the other end.

- **What it measures:** download, upload, ping, jitter, packet loss and bufferbloat graded A to F.
- **Always on:** the server keeps answering with the screen off, with a notification showing the test in progress and the last result.
- **History:** every test is saved with the device that ran it, with averages, a chart, filters and CSV export.
- **Test page** in English and Spanish, with its own browser icon.
- **Free with ads** on the Server and History screens, never on the test page. **Lanvio Pro**, a one-time purchase, removes them for good.
