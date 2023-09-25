Building a bot requires setting up an `Experiment`. An experiment brings together various features and information that ultimately dictates the behavior and knowlege of the bot. To create a basic bot, you'll only need a prompt.

### Some Experiment Features
#### Prompt
This serves as the initial instruction for your bot. A prompt can be as simple as "You are a helpful assistant".

#### Temperature
The temperature parameter influences the randomness of your bot's responses. For a detailed explanation of how to use and fine-tune the temperature parameter, check out [this article.](https://www.coltsteele.com/tips/understanding-openai-s-temperature-parameter), but the default value should be fine for most use-cases.

#### Source Material
If you have specific material that you want your bot to draw knowledge from, you can create source material within your experiment. This allows your bot to answer questions and provide information based on the content you provide. To allow the bot to utilize the source material, you need to include the `{source_material}` key in your prompt where you want the source material to be included.

#### Safety Layer
The safety layer allows you to review user or bot messages to determine their safety. You can specify a prompt that will be used to assess the safety of the content. If the content is deemed unsafe, the bot will be prompted to formulate an appropriate response.

#### Synthetic voice
This allows your bot to use a synthetic voice when responding to voice notes, provided that the user's communication channel supports them. Otherwise, the bot will respond with text.

Only [AWS Polly](https://aws.amazon.com/polly/) is currently supported.
To set up a synthetic voice for your bot, you'll need to configure the following environment variables:

```Shell
AWS_POLLY_ACCESS_KEY_ID
AWS_POLLY_SECRET_KEY
AWS_POLLY_REGION
```

#### No Activity Ping
Configure the activity settings to determine when your bot should prompt the user to respond. The activity config dictates the timing and frequency of these prompts, ensuring a seamless interaction with the user. See the [no activity ping](https://github.com/dimagi/open-chat-studio/wiki/No-Activity-Ping) page for more information.

#### Agents
See the LangChain page on [Agents](https://docs.langchain.com/docs/components/agents/).