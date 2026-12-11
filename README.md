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

## Colors

![Color options](color-options.png)

The card's colors are set in the `variables:` section near the top of `envelope-mail-card.yaml`. To change them, replace that whole section with one of the options below. You can also type in your own colors (any CSS color works, such as `'#2e7d32'` or `'teal'`).

| Variable | What it colors |
|---|---|
| `paper_light`, `paper_mid`, `paper_dark` | The envelope, from lightest to darkest |
| `letter` | The letter that peeks out |
| `seal_light`, `seal_dark` | The wax seal (`seal_dark` also colors "You've got mail") |
| `seal_text` | The number on the seal |
| `highlight` | The "3 unread emails" caption |

### Match my theme

Uses the colors of whatever Home Assistant theme you're running, and changes with it when you switch themes or go between light and dark mode.

```yaml
variables:
  paper_light: 'color-mix(in srgb, var(--card-background-color) 82%, var(--primary-text-color))'
  paper_mid: 'color-mix(in srgb, var(--secondary-background-color) 85%, var(--primary-text-color))'
  paper_dark: 'color-mix(in srgb, var(--secondary-background-color) 80%, black)'
  letter: 'color-mix(in srgb, var(--card-background-color) 10%, white)'
  seal_light: 'color-mix(in srgb, var(--primary-color) 65%, white)'
  seal_dark: 'var(--primary-color)'
  seal_text: 'var(--text-primary-color)'
  highlight: 'var(--primary-color)'
```

### Classic kraft (default)

```yaml
variables:
  paper_light: '#f3e3c0'
  paper_mid: '#e6d0a3'
  paper_dark: '#d9c39a'
  letter: '#fffdf7'
  seal_light: '#ef5350'
  seal_dark: '#b71c1c'
  seal_text: '#ffffff'
  highlight: '#ffca28'
```

### Crisp white

```yaml
variables:
  paper_light: '#ffffff'
  paper_mid: '#eef1f5'
  paper_dark: '#d5dbe3'
  letter: '#ffffff'
  seal_light: '#42a5f5'
  seal_dark: '#1565c0'
  seal_text: '#ffffff'
  highlight: '#64b5f6'
```

### Airmail blue

```yaml
variables:
  paper_light: '#e3f2fd'
  paper_mid: '#bbdefb'
  paper_dark: '#90caf9'
  letter: '#fffdf7'
  seal_light: '#ef5350'
  seal_dark: '#c62828'
  seal_text: '#ffffff'
  highlight: '#90caf9'
```

### Holiday green

```yaml
variables:
  paper_light: '#c8e6c9'
  paper_mid: '#a5d6a7'
  paper_dark: '#81c784'
  letter: '#fffdf7'
  seal_light: '#ef5350'
  seal_dark: '#b71c1c'
  seal_text: '#ffffff'
  highlight: '#ef5350'
```

### Midnight

```yaml
variables:
  paper_light: '#546e7a'
  paper_mid: '#455a64'
  paper_dark: '#37474f'
  letter: '#eceff1'
  seal_light: '#ffd54f'
  seal_dark: '#ff8f00'
  seal_text: '#263238'
  highlight: '#ffd54f'
```

### Rose

```yaml
variables:
  paper_light: '#fce4ec'
  paper_mid: '#f8bbd0'
  paper_dark: '#f48fb1'
  letter: '#fffdf7'
  seal_light: '#ba68c8'
  seal_dark: '#6a1b9a'
  seal_text: '#ffffff'
  highlight: '#f48fb1'
```

## Make it update quickly

By default the IMAP integration uses *Push-IMAP*, where the mail server is supposed to tell Home Assistant when something changes. Gmail often doesn't, so the count can lag by up to about 30 minutes, and the envelope keeps showing mail you've already read.

To fix it, go to Settings → Devices & services → IMAP → your account → **Configure**, and turn **off** "Enable Push-IMAP". Home Assistant then checks the inbox itself, and the card updates within about 10 to 20 seconds of new mail arriving or being read.

On a sections dashboard the card spans the full width of its section. To make it narrower, change or remove the `grid_options` lines.

Made by cowboysdude. MIT License.
