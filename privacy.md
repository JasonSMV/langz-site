# Langz privacy policy

Effective 30 November 2026.

Langz is a browser extension for learning a language from video subtitles. This policy describes what the extension does with your data.

## Summary

- Langz has no server and no account. The developer receives none of your data.
- Your learning data (words, knowledge states, study cards, captured audio and screenshots, settings, and imported dictionaries) is stored only in your browser.
- Langz sends data only when you use a feature that needs it, and only to the service that feature names.
- Langz has no analytics, telemetry, advertising, or tracking, and never sells data.

## Data stored on your device

Langz stores your learning data in your browser's extension storage. It stays there until you delete it in Langz or uninstall the extension. Export and restore files are created and read only when you choose to.

API keys you enter for an AI provider are stored in extension storage on your device. They are never shown again after entry and are included in an export only if you choose to encrypt them with a passphrase.

The ChatGPT and Claude options reuse the account you are already logged in to in your browser. For Claude, Langz checks that your claude.ai login cookie exists and your browser attaches it to requests to claude.ai; Langz does not store, show, export, or send that cookie anywhere else. For ChatGPT, a Langz script inside the background chatgpt.com tab uses your existing chatgpt.com login to send your message; it does not store the login token or send it anywhere except chatgpt.com. These options are experimental and not supported by OpenAI or Anthropic; their handling of your messages follows your account's terms and settings.

## Data that leaves your device

Langz sends data only when you act, and only to the destination shown in the extension:

| Feature | What is sent | Sent to |
| --- | --- | --- |
| Online dictionary lookup | The word or phrase you look up | The dictionary site you chose |
| AI chat sources | The prompt you send, which may include the subtitle sentence | The AI chat site you chose |
| AI conversations with your API key | Your messages and any subtitle text you include, with your API key | The AI provider you configured (for example OpenAI or Anthropic) |
| AI conversations with your ChatGPT account (experimental, off until you turn it on) | Your messages and any subtitle text you include | chatgpt.com, through a background chatgpt.com tab that Langz opens for the conversation and closes when it ends |
| AI conversations with your Claude account (experimental, off until you turn it on) | Your messages and any subtitle text you include, with your claude.ai login cookie, which your browser attaches | claude.ai |
| AI availability check | A plain request for a small public file, which can switch an AI off if it stops working. It contains nothing about you or your learning data. Langz makes it when you use an AI. | jasonsmv.github.io |
| Anki export | Your study card | Anki on your own computer, through AnkiConnect |

Video, subtitles, and pages you open are loaded by the sites that serve them, as they would be without Langz. Langz reads subtitle text from the video you are watching so you can study it; that text is not sent anywhere unless you use one of the features above.

Data you send to a third-party service is handled under that service's privacy policy.

## Website access

Langz asks for access to the websites you visit so it can show its learning surface on video pages, find subtitles, and add its toolbar to the dictionary window. It uses this access only for those features and does not collect your browsing history.

## Chrome Web Store Limited Use

The use of information received from Google APIs and the Chrome Web Store will adhere to the Chrome Web Store User Data Policy, including the Limited Use requirements. Langz uses data only to provide its single purpose, does not transfer it except as described above, does not use it for advertising, and does not allow humans to read it.

## Deleting your data

Delete individual cards and dictionaries in Langz, or uninstall the extension to delete everything Langz stored in your browser.

## Changes

If this policy changes, the new version is posted here with a new effective date, and changes in how Langz handles data are shown in the extension.

## Contact

Questions: open an issue at <https://github.com/JasonSMV/langz-site/issues>.
