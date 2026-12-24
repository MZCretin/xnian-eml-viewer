# EML Viewer

Open an .eml email file in your browser without Outlook or another mail program. See the sender, the subject, the message, and save every attachment. Nothing is uploaded.

**[Try the live online demo](https://xnian.app/files/eml-viewer/?utm_source=github&utm_medium=referral&utm_campaign=eml_viewer)**

## Run locally

Download this repository, extract it, and serve its directory with Python 3.

```sh
python3 -m http.server 8000
```

Open http://localhost:8000/. Keep all repository files together. The application is ready to use without a build step. A current browser is required. Camera and microphone tools require browser permission and a secure origin such as localhost or HTTPS. Video features depend on browser codec support and available memory.

## Source

- index.html contains the English interface.
- app.js contains the readable application logic and bundled dependencies.
- styles.css contains the responsive styling.

## Privacy

Files are processed on your device. The standalone tool contains no analytics or upload endpoint. Demo links open XNian Studio with GitHub referral parameters.

## How to open an .eml file

1. **Drop the email file on the page.** An .eml file is a saved email, as forwarded or exported by Gmail, Outlook, Apple Mail, or Thunderbird. The message is read in your browser.
2. **Read the message.** The sender, recipients, subject, and date appear above the text. The message itself is shown in a sealed frame where nothing can run.
3. **Save the attachments.** Photos, PDFs, and other files that came with the email are listed under the message. Press Save next to each one to store it on your device.

## Frequently asked questions

### Is it safe to open an email this way?

Yes. The message is shown in a frame that cannot run scripts, and it cannot reach the rest of the page. Tracking images from remote servers stay blocked until you press Show remote images, because loading them can tell the sender that you opened the mail.

### Why does the page ask before showing images?

Many emails contain images that are fetched from the internet when the mail is opened. Senders use them to see who reads a message and when. The page blocks them by default. Press the button if you want to see them.

### What is an .eml file?

It is an email message saved as a file, in the standard internet mail format. Opening it shows exactly what the recipient would have seen, including the attachments. Outlook's .emlx files and other files in the same format usually open as well.

### Can I reply to or forward the message?

No. This tool only shows a saved email. To answer, import the file into your mail program.

### Are my emails uploaded?

No. The file is read by your own browser, and attachments are saved from there. Nothing is sent to a server.

## License

MIT © 2026 MZCretin. See [LICENSE](LICENSE). Bundled dependencies retain their licenses in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
