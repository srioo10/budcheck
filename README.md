# BudCheck

BudCheck is a single web page that tells you whether your own Bluetooth earbuds or headphones answer the Airoha RACE debug protocol over Bluetooth LE. RACE is the protocol behind CVE-2025-20700, CVE-2025-20701 and CVE-2025-20702, which ERNW disclosed in 2025.

## What it checks

You pick your device in the browser's Bluetooth chooser. The page connects to it, looks for the two known RACE GATT services (Airoha's default one and the one Sony uses), and if one is there it sends a single "get build version" command and waits for the reply.

## How to use it

Open the page in Chrome or Edge on Android, Windows, macOS or ChromeOS. Firefox and Safari do not support Web Bluetooth, and no browser on iPhone or iPad does. On Linux, Chrome needs `chrome://flags/#enable-experimental-web-platform-features` turned on.

Then:

1. Put the earbuds in pairing mode, or at least turn them on and keep them close.
2. Close the maker's app so it is not holding the connection.
3. Press "Check my earbuds" and pick the device.

The page has to be served over https or from localhost. To run it yourself:

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

There is no hosted copy yet.

## What a result means

- **Answered a RACE command.** The device replied to the version request, so RACE is reachable over Bluetooth LE from your phone or computer. On firmware without the 2025 fixes, ERNW showed that anyone in Bluetooth range can use RACE without pairing to read memory, take the device's pairing keys and pose as it to your phone. Update the firmware through the maker's app, check again, and keep the earbuds off or in their case when you are not using them. Unpair them from phones and laptops you no longer use. The page talks through your browser, which may reuse your existing pairing, and fixed firmware may still answer a harmless version request, so this is a strong reason to update, not proof of a breach.
- **RACE service visible but no answer.** The service is there but the version request got no reply. ERNW's own checker treats a visible RACE service as a sign of CVE-2025-20700. Update anyway.
- **No RACE service found.** Neither known RACE service showed up over Bluetooth LE. That is a good sign, not a clean bill of health; see the limits below.
- **Timeout, cancelled, unsupported browser, Bluetooth off.** The check did not run to the end. Nothing is known about the device.

## Limits

- Bluetooth LE GATT only. RACE also runs over Bluetooth Classic (RFCOMM), and CVE-2025-20701 is a Bluetooth Classic pairing flaw. Browsers cannot open RFCOMM connections, so neither can be checked here.
- False negatives happen. Some devices only expose the service in pairing mode, some may use a RACE service UUID this page does not know, and a busy device may not answer.
- A clean result is not a guarantee. For a fuller check use ERNW's [RACE Toolkit](https://github.com/auracast-research/race-toolkit) on a computer. Its `check` command also tests Bluetooth Classic.

## Safety

The page only checks. It sends exactly one read-only RACE command, "get build version" (`0x1E08`), to the device you picked in your browser's own chooser, reads the reply and disconnects. It does not read memory or flash, does not ask for link keys, writes nothing to the device and contains no exploit code. It cannot scan for or reach other people's devices, because the browser only hands it the one device you chose. There is no server; nothing you see is sent anywhere.

## Testing

`node --test` runs the unit tests for the packet code in `race.js`.

`?mock=vulnerable`, `?mock=absent` (or any result name, such as `?mock=timeout`) shows a fake result for UI testing, with a yellow "mock" label on screen. `tools/fake-bluetooth.js` is a stand-in for `navigator.bluetooth` that can be injected into a headless browser to run the real check code end to end without hardware. Neither replaces a test against real earbuds.

## Credit

The vulnerabilities, the RACE protocol details and the packet layout all come from ERNW's research by Dennis Heinze and Frieder Steinmetz and their RACE Toolkit. BudCheck is an independent page and is not made or endorsed by ERNW, Airoha or any headphone maker. Sources are listed in [docs/SOURCES.md](docs/SOURCES.md).

## License

MIT, see [LICENSE](LICENSE).
