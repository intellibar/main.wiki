The estimated usage in IntelliBar makes it easier to keep track of your [API usage](https://platform.openai.com/account/usage).

The cost of a prompt (or a question) depends on:
- the model used -- ex: `GPT-4` is much more expensive than `GPT-3.5` (the default)
- the length of the current chat
- the length of the prompt
- the length of the response

To reduce spending, keep your chats small, ex: for a new topic, start a new chat -- in addition to reducing the cost, this should also improve the quality of the responses.

We also recommend that you set a usage limit in https://platform.openai.com/account/billing/limits to make sure you never spend more than you want.

### How is the estimated usage calculated?

The estimated is calculated based on the the rates at https://openai.com/pricing. 

### Why is the estimated usage different from the actual usage?

If you use the APIs outside of IntelliBar, including in the OpenAI Playground, your actual usage will be higher than the estimated usage in IntelliBar. The estimated usage is only for the IntelliBar usage.
