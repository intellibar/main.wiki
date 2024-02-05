You can set a local folder of `.md` files to use as `templates`. To use a template just type the name of the file at the start of your prompt or question.

Ex: `mac how to show my Google Calendar events in the Calendar app` -- here `mac` is the name of the template and it corresponds to a `mac.md` file.

Here's what the content of `mac.md` might look like.

```md
This is an question about macOS.
I need a short answer that assumes a high level of familiarity with the subject.
Use `code spans` to highlight key phrases.

The question:
```

## Placeholders

You can use `{selection}` and `{argument}` placeholders in your templates. These will be replaced with the current selection and the text after the template name.

## Properties

You can also add this at the top of a template to make sure responses use `GPT-4`:

```md
---
model: gpt-4
---
```