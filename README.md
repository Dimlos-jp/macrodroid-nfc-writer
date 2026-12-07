# MacroDroid NFC Tag Writer

A single web page that rewrites a MacroDroid NFC tag with an Android Application Record (AAR).

## Why

On some phones (e.g. Xiaomi / HyperOS), reading a MacroDroid NFC tag shows an "NFC service"
notification, and the NFC Tag trigger only fires after tapping "Open". When the tag also
contains an AAR for MacroDroid, the system launches MacroDroid directly and the trigger
fires without the notification.

## Usage

Open the page in Chrome on Android.

1. Write the tag with MacroDroid's NFC Tag trigger as usual.
2. Tap **Read tag** and hold the tag to the phone. The tag name is filled in.
3. Make sure **Add AAR** is checked, tap **Write tag** and hold the tag again.

The first time, Chrome asks for permission to use NFC. Allow it.

## Notes

- The tag's whole content is replaced with two records: the MacroDroid record
  (absolute URI `macrodroid://tag/<name>`) and the AAR (`com.arlosoft.macrodroid`).
- Requires a browser with Web NFC (Chrome on Android) and HTTPS.
- To undo, write the tag again with MacroDroid.
- Tested on POCO F6 Pro (HyperOS) and a Samsung Galaxy with an NTAG216 tag.
- If writing fails, hold the tag still against the phone and tap Write tag again.
- MacroDroid 6.3.4 (beta) and later add the AAR automatically when writing NFC tags, so this page is only needed for tags written with older versions.
