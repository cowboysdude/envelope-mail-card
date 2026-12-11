# Envelope mail card for Home Assistant

A dashboard card that shows your unread email count as a paper envelope.

- **No unread mail:** a closed envelope with "No new mail".
- **Unread mail:** the flap opens, a "You've got mail" letter peeks out and bobs, and a red wax seal shows the count.
- Tap to open your mailbox; press and hold for details.

![Envelope mail card](envelope-mail-card.gif)

## What you need

1. **button-card**, installed from HACS (or the Home Assistant Marketplace on 2026.11 and later).
2. The **IMAP** integration (Settings → Devices & services → Add integration → IMAP). Gmail, Yahoo and Outlook need an *app password*, not your normal password. Leave the search set to `UnSeen` so it counts unread mail.

## Set it up

1. Find your IMAP sensor's entity ID (Settings → Entities, search "IMAP"). It looks like `sensor.imap_you_gmail_com_messages`.
2. Open `envelope-mail-card.yaml` and replace `sensor.YOUR_IMAP_SENSOR` with that ID.
3. If you don't use Gmail, change `url_path` to your webmail address.
4. Add a card to your dashboard, choose **Manual**, and paste the YAML.

## Make it update quickly

By default the IMAP integration uses *Push-IMAP*, where the mail server is supposed to tell Home Assistant when something changes. Gmail often doesn't, so the count can lag by up to about 30 minutes, and the envelope keeps showing mail you've already read.

To fix it, go to Settings → Devices & services → IMAP → your account → **Configure**, and turn **off** "Enable Push-IMAP". Home Assistant then checks the inbox itself, and the card updates within about 10 to 20 seconds of new mail arriving or being read.

On a sections dashboard the card spans the full width of its section. To make it narrower, change or remove the `grid_options` lines.

Made by cowboysdude. MIT License.
