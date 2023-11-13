IntelliBar sends your questions to the ChatGPT API and nobody else, not even us.

Here are the only request it sends to us:
- Check for updates request, a few times a day.
- Activation request on activating a license.
- Usage request that includes app and OS versions, settings, and use count for certain features.

Here's an example of of the data that gets sent:

```json5
{
  // settings
  "shc_open": "⇧⌘Space",
  "shc_qq": "⌘J",
  "shc_dict": "⌃J",
  "model": "GPT-3.5",
  "model_temp": "Low",
  
  // features
  "dict": 8,
  "chat_ask": 32,
  "chat_srch": 3,
  "qq_ask": 320,
  "qq_ask_file": 5,
  "qq_ask_sl": 206,
  
  // environment
  "os_v": "13.6.0",
  "app_v": "0.12.0",
  "licensed": true,
}
```
