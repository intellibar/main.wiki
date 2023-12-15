You can set a local folder of `.md` files to use as `templates`. To use a template just type the name of the file at the start of your prompt or question.

Ex: `mac how to show my Google Calendar events in the Calendar app` -- here `mac` is the name of the template and it corresponds to a `mac.md` file.

Here's what the content of `mac.md` might look like.

```md
This is an question about macOS.
I need a short answer that assumes a high level of familiarity with the subject.
Use `code spans` to highlight key phrases.

The question:
```

You can also set properties like this:

```md
---
model: gpt-4
---
This is an question about macOS.
I need a short answer that assumes a high level of familiarity with the subject.
Use `code spans` to highlight key phrases.

The question:
```