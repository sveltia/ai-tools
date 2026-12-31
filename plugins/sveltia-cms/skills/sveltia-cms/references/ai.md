# AI and Translation Services

An overview of third-party integrations, the AI model setup, custom models (`ai_providers`), the AI Assistant that chats about an entry and proposes changes, AI image description and generation, and translation services. For stock photos, see `media-external.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Integrations

Sveltia CMS supports integration with various third-party services to enhance its functionality. These integrations allow users to connect Sveltia CMS with external tools for media management, stock photos and videos, AI models, translations and more.

**Future Plans**

More integration options, including analytics tools, may be added in future releases.

### Media Storage Providers

Sveltia CMS can be connected to external media storage providers such as cloud storage services or digital asset management systems to manage and utilize media assets.

See the [Media Storage](https://sveltiacms.app/docs/media/cloud) guide for available media storage options and instructions on how to set up and use external media storage providers with Sveltia CMS.

### Stock Photo and Video Providers

Sveltia CMS supports integration with popular stock photo and video services to easily add images and videos to your content.

See the [Stock Photos and Videos](https://sveltiacms.app/docs/integrations/stock-photos) guide for detailed instructions on how to set up and use these services within Sveltia CMS.

### YouTube

The [Video field](https://sveltiacms.app/docs/fields/video#youtube-videos) can link YouTube videos. Paste a link, or search for a video with your own API key.

### AI Services

Sveltia CMS can connect to AI models from Anthropic, DeepSeek, Google, Mistral AI and OpenAI, as well as custom providers such as a gateway or a local model.

See the [AI Services](https://sveltiacms.app/docs/integrations/ai) guide for the supported models, how to get and manage API keys, and how to add a custom provider.

The following features use these services:

- [AI Assistant](https://sveltiacms.app/docs/integrations/ai/assistant): Chat with a model about an entry in the Content Editor, and let it search the web and propose changes to the fields.
- [Images](https://sveltiacms.app/docs/integrations/ai/images): Write the alternative text and description of an image, suggest tags, find the focal point or generate a new image.
- [Translation](https://sveltiacms.app/docs/integrations/ai/translation): Translate text fields from another locale with one click in the Content Editor. Google Cloud Translation, which isn’t a large language model (LLM), is also supported.

Source: https://sveltiacms.app/docs/integrations

---

## AI Services

Sveltia CMS can connect to large language models (LLMs) from several providers. All AI-powered features share the setup described on this page.

### Features

The following features are currently available.

- [AI Assistant](https://sveltiacms.app/docs/integrations/ai/assistant): Chat with a model about an entry in the Content Editor, and let it [search the web](https://sveltiacms.app/docs/integrations/ai/assistant#searching-the-web) and propose changes to the fields.
- [Image description](https://sveltiacms.app/docs/integrations/ai/images#image-description): Write the alternative text and description of an image, suggest tags and find the focal point with one click.
- [Image generation](https://sveltiacms.app/docs/integrations/ai/images#image-generation): Generate an image from a description in the Select Image dialog or the Asset Library. It uses [image models](https://sveltiacms.app/docs/integrations/ai/images#supported-models) from Google and OpenAI instead of the models listed below.
- [SEO text](https://sveltiacms.app/docs/fields/seo#generating-text-with-ai): Write the title and description of an [SEO field](https://sveltiacms.app/docs/fields/seo) from the title and body of the entry with one click.
- [Translation](https://sveltiacms.app/docs/integrations/ai/translation): Translate text fields from another locale with one click in the Content Editor. Google Cloud Translation, which isn’t an LLM, is also supported.

### Supported Models

The following models are built in:

- Anthropic: [Claude Haiku 5.5, Sonnet 5.6, Opus 5.6 and Fable 5.2](https://platform.claude.com/docs/en/about-claude/models/overview)
- DeepSeek: [DeepSeek V4.1 Flash and V4 Pro](https://api-docs.deepseek.com/quick_start/pricing)
- Google: [Gemini 3.5 Flash-Lite, 3.6 Flash, 3.8 Flash, Helium, 4 Neon and 4 Carbon](https://aistudio.google.com/docs/models)
- Mistral AI: [Mistral Small 4 and Large 4](https://docs.mistral.ai/getting-started/models/models_overview/)
- OpenAI: [GPT-6 Luna, GPT-6.1 Terra, GPT-6.2 Sol and GPT-6.3 Astra](https://developers.openai.com/api/docs/models)

You can also add any other model whose endpoint is compatible with the Chat Completions, Responses or Messages API, such as a gateway or a local model. See [Custom AI Models](https://sveltiacms.app/docs/integrations/ai/custom-models).

### Choosing a Provider

A few notes to help you choose a provider:

- Google and Mistral AI offer free tiers, while other providers require a paid plan. Google’s free tier doesn’t include image generation.
- Claude Max, Ultra and Team subscriptions include [monthly API credits](https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans), so you probably don’t need to purchase credits separately.
- With [Gemini’s free tier](https://aistudio.google.com/docs/pricing), API input and output may be used to improve Google’s products. As the terms state, do not send sensitive or confidential information while using the free tier. Consider using the paid plan or another provider if this is a concern.
- DeepSeek may refuse to process content on certain politically sensitive topics, since it’s required to follow local rules and regulations in China.

### Getting an API Key

You need to obtain an API key from the provider of your choice. Some providers may require you to set up billing information, even for free tiers. A [custom model](https://sveltiacms.app/docs/integrations/ai/custom-models#api-keys) may not need a key at all.

See the instructions below for each provider:

- Anthropic
  1.  Sign in or sign up for [Claude Developer Platform](https://docs.claude.com/en/docs/api/overview).
  1.  Add a credit balance (minimum $5) to your account. If you use the Max, Ultra or Team plan, [claim your credit](https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans#h_930087d05c) instead.
  1.  Create a [new API key](https://platform.claude.com/settings/keys) and copy it.
- DeepSeek
  1.  Sign in or sign up for [DeepSeek Platform](https://platform.deepseek.com/).
  1.  Add a credit balance (minimum $2) to your account.
  1.  Create a [new API key](https://platform.deepseek.com/api_keys) and copy it.
- Google Gemini
  1.  Sign in or sign up for [Google AI Studio](https://aistudio.google.com/).
  1.  A new [API key](https://aistudio.google.com/api-keys) is created automatically for your account. Copy it, or create a new one if needed.
- Mistral AI
  1.  Sign in or sign up for [Mistral AI Console](https://console.mistral.ai/).
  1.  Add a credit balance if needed. The free tier is [rate limited](https://docs.mistral.ai/admin/user-management-finops/tier).
  1.  Create a [new API key](https://console.mistral.ai/home?profile_dialog=api-keys) and copy it.
- OpenAI
  1.  Sign in or sign up for [OpenAI Platform](https://platform.openai.com/) and create a new project.
  1.  Add a credit balance (minimum $5) to your account.
  1.  Create a [new API key](https://platform.openai.com/api-keys) and copy it.

If your site uses a Content Security Policy (CSP), you may need to update it to allow requests to the provider. See the [CSP documentation](https://sveltiacms.app/docs/security/csp) for more details.

### Managing API Keys

Users can enter their API keys in the AI panel of the Settings dialog. The keys are stored in the browser’s local storage, so users don’t need to enter them every time. The AI Assistant’s [web search](https://sveltiacms.app/docs/integrations/ai/assistant#search-api-key) takes a separate key for Firecrawl, which is managed in the same panel.

**Multi-user setups**

If your CMS instance is used by multiple users, each of them needs an API key to use the AI features.

With [Sveltia CMS Additions](https://sveltiacms.app/docs/additions), an admin can enter the API keys for AI and translation services once in the [Credentials](https://sveltiacms.app/docs/additions/administration#credentials) section of the Administration page, and everyone who signs in uses them. Without it, an admin needs to distribute the API keys to all users.

Alternatively, each user can provide their own API key. However, this is not recommended for instances with non-technical users, because generating and managing API keys may be challenging for them.

### Custom Models

If the model you want isn’t built in, you can add it yourself. A developer can add models for everyone with the `ai_providers` configuration option, and users can add models of their own in the Settings dialog. See [Custom AI Models](https://sveltiacms.app/docs/integrations/ai/custom-models) for details.

Source: https://sveltiacms.app/docs/integrations/ai

---

## AI Assistant

The AI Assistant is a chat panel in the [Content Editor](https://sveltiacms.app/docs/ui/content-editor/sidebar#ai-assistant-panel) sidebar. Ask an AI model to review an entry, answer questions about it or draft new content, without copying text to another app and back.

The assistant can also [search the web](#searching-the-web) for up-to-date information, and propose changes to the fields. Your entry stays as it is until you’ve [reviewed and applied](#reviewing-changes) them.

### Requirements

You need an API key for one of the [supported models](https://sveltiacms.app/docs/integrations/ai#supported-models). See [Getting an API Key](https://sveltiacms.app/docs/integrations/ai#getting-an-api-key) for how to obtain one. A [custom model](https://sveltiacms.app/docs/integrations/ai/custom-models#api-keys) may not need a key at all. [Searching the web](#searching-the-web) takes a second key, for the search service.

If your site uses a Content Security Policy (CSP), you may need to update it to allow requests to the provider, and to Firecrawl if you search the web. See the [CSP documentation](https://sveltiacms.app/docs/security/csp) for more details.

### Chatting About an Entry

1. Open an entry, then click the AI Assistant button in the sidebar. On a small screen, the panel is listed in the 3-dot menu.
1. Select a model below the message box, where the models are grouped by provider. Your choice is remembered.
1. Type a message and press Enter, or click one of the suggested messages. Press Shift+Enter to start a new line.
1. Paste an API key if prompted. The key is stored in the browser, so you only need to enter it once for each provider.

The answer appears as the model writes it. Click the Stop button to end it early. The text received so far is kept, but any proposed changes to the fields are not.

#### Chat History

Each entry has a single chat, which is kept in the browser. It’s still there when you open the entry again, but not in another browser or on another device, and other users can’t see it.

In a [single-file collection](https://sveltiacms.app/docs/collections/entries/single-file), the chat about a saved entry isn’t kept once you close the entry.

Only the latest 30 messages are sent to the model, or fewer if they’re very long, so it may not remember the beginning of a long chat.

#### Sharing the Entry

By default, the model is given the entry as it is in the editor, including your unsaved changes:

- the collection name and the path of the entry file
- the fields, with their labels, hints and options
- the values in the locale you’re editing

The values of [Hidden fields](https://sveltiacms.app/docs/fields/hidden) are included, but fields in a hidden [field group](https://sveltiacms.app/docs/field-groups) are left out, as are the values in other locales. The exception is a hidden group in an [editor component](https://sveltiacms.app/docs/field-groups#editor-components): its values are part of the rich text, which is included as is. A [very long value](#long-values) is cut short.

To ask something without sharing the entry, turn off **This entry** above the message box. The assistant then can’t propose changes.

##### Long Values

How much of the entry is sent depends on the token limits of the selected model. One character is counted as one token, which is a cautious estimate for most languages. Anything over these limits is cut short:

- **All values together**: half of the model’s maximum input tokens, but at least 100,000 and at most 200,000 characters.
- **A single value**: the model’s maximum output tokens, because the assistant rewrites a value as a whole and it has to fit in the answer. The limit is at least 20,000 characters and at most the limit for all values.

The built-in models need no setup. Mistral doesn’t publish the maximum output of its models, so they’re limited to 20,000 characters per value.

A custom model is limited to 20,000 characters per value and 100,000 characters in total unless you set its [token limits](https://sveltiacms.app/docs/integrations/ai/custom-models#token-limits).

The entry is sent with every message, so the longer it is, the more each message costs.

#### Attaching Files

Click the paper clip button to attach images or text files, such as a draft to turn into a post. You can also drop files onto the panel or paste them into the message box.

- A message can have up to 10 files.
- Images can only be sent to a model that accepts them. Large ones are first scaled down to fit within 1568 × 1568 pixels.
- Text files, such as Markdown, CSV and JSON, need to be in UTF-8 or UTF-16, and 5 MB or smaller. Only the first 50,000 characters are sent.
- PDF and Office documents aren’t supported.

An attached image is only for the model to look at. The assistant can’t add it to the entry.

### Searching the Web

Turn on **Search the web**, next to **This entry** above the message box, to let the model look things up, such as recent news or a fact it isn’t sure about. It’s off by default, and your choice is remembered in the browser.

The model decides when to search, up to 5 times per answer, and gets up to 5 results each time. It sees the title, URL and an excerpt of each result, not the whole page.

Each search query is shown while the model searches. The pages the answer links to are then listed below it as **Sources**, or all the pages found if it links to none. The chat history keeps only these links, not the search results themselves.

#### Search API Key

Searches are run by [Firecrawl](https://www.firecrawl.dev/), so you need a Firecrawl API key in addition to the one for the AI model. Sign up for Firecrawl, [create a key](https://www.firecrawl.dev/app/api-keys) and paste it when prompted. The key is stored in the browser, so you only need to enter it once.

You can also manage the key in the AI panel of the Settings dialog. With [Sveltia CMS Additions](https://sveltiacms.app/docs/additions), an admin can [share one key](https://sveltiacms.app/docs/additions/administration#credentials) with everyone who signs in.

#### Supported Models

Web search works with any model that supports tool calling, whether it’s built in or a [custom model](https://sveltiacms.app/docs/integrations/ai/custom-models). If a custom model can’t call tools, set its [`toolCalling`](https://sveltiacms.app/docs/integrations/ai/custom-models#model-options) option to `false`. The CMS then asks you to select another model or turn off web search.

### Reviewing Changes

Ask the assistant to write, change, fix or translate something, and it proposes changes to the fields. Each one is shown below the answer with the value before and after.

- Click **Apply** to change the field, or **Apply All** to accept all the changes at once, except those to fields you’ve edited since you sent the message.
- Click **Discard** to dismiss a change.
- Click **Undo** to bring the previous value back. The button is available until you save or close the entry.

Applied changes are unsaved changes like any others. Check them, then save the entry to keep them.

If you’ve edited a field since you sent the message, its button says **Apply Anyway**, as applying the change would overwrite your edit.

#### What Can Be Changed

The assistant can change these field types: Boolean, Color, DateTime, Number, RichText, Select, String and Text. It can also change a List field without subfields.

With [i18n](https://sveltiacms.app/docs/i18n) enabled, it can propose changes to another locale that’s turned on for the entry, for example to translate the text you’re editing.

It can’t:

- change a read-only field, or any field while the entry is locked
- add, remove or reorder the items of a List field with subfields, though it can change the fields within the items
- change a value that was [cut short because of its length](#long-values), as the rest would be lost

### Privacy and Cost

Messages, attached files and, unless you turn it off, the entry are sent from your browser directly to the provider of the selected model. They don’t go through any Sveltia server.

With [web search](#searching-the-web) turned on:

- The model writes the search queries, which may include text from the entry. They’re sent from your browser directly to Firecrawl.
- The search results are sent to the provider of the model, which adds to the tokens you pay for.
- Firecrawl charges credits for searches. See the [Firecrawl Search documentation](https://docs.firecrawl.dev/features/search) for the current cost.

The model doesn’t remember anything between messages, so the recent messages, with their attachments, are sent again each time along with the entry. A long chat with many attachments therefore costs more than a short one.

See [Choosing a Provider](https://sveltiacms.app/docs/integrations/ai#choosing-a-provider) for how the providers differ in cost and data usage.

**Check the Answers**

AI models make mistakes. Review what they write, especially facts, names and numbers, before you publish it.

Web pages can also be wrong, or written to mislead the model. Check the sources of an answer before you rely on it, and look at where a link goes before you click it.

### Configuration

No configuration is required. Use the `assistant` option under `editor` to give the model instructions, turn off web search or turn off the panel.

#### Adding Instructions

Use `instructions` to tell the model about your site, such as its audience, tone and spelling. They’re added to every message, so users don’t have to repeat them:

```yaml YAML
editor:
  assistant:
    instructions: |
      This is a blog about hiking for beginners.
      Use Canadian spelling and a friendly tone.
```

```toml TOML
[editor.assistant]
instructions = """
This is a blog about hiking for beginners.
Use Canadian spelling and a friendly tone.
"""
```

```json JSON
{
  "editor": {
    "assistant": {
      "instructions": "This is a blog about hiking for beginners.\nUse Canadian spelling and a friendly tone."
    }
  }
}
```

```js JavaScript
{
  editor: {
    assistant: {
      instructions:
        "This is a blog about hiking for beginners.\nUse Canadian spelling and a friendly tone.",
    },
  },
}
```

A collection, a file in a file collection or a [Hugo index file](https://sveltiacms.app/docs/collections/entries/listings#managing-hugo-s-special-index-file) can have its own instructions. They’re added to those set at a higher level rather than replacing them. For example, this only applies to the `recipes` collection:

```yaml YAML
collections:
  - name: recipes
    label: Recipes
    folder: /content/recipes
    editor:
      assistant:
        instructions: Give every quantity in metric units.
```

```toml TOML
[[collections]]
name = "recipes"
label = "Recipes"
folder = "/content/recipes"
[collections.editor.assistant]
instructions = "Give every quantity in metric units."
```

```json JSON
{
  "collections": [
    {
      "name": "recipes",
      "label": "Recipes",
      "folder": "/content/recipes",
      "editor": {
        "assistant": {
          "instructions": "Give every quantity in metric units."
        }
      }
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "recipes",
      label: "Recipes",
      folder: "/content/recipes",
      editor: {
        assistant: {
          instructions: "Give every quantity in metric units.",
        },
      },
    },
  ],
}
```

The instructions are part of the configuration file, so don’t put anything confidential in them.

#### Turning Off Web Search

Users can [search the web](#searching-the-web) by default. Set `web_search` to `false` to remove the **Search the web** button:

```yaml YAML
editor:
  assistant:
    web_search: false
```

```toml TOML
[editor.assistant]
web_search = false
```

```json JSON
{
  "editor": {
    "assistant": {
      "web_search": false
    }
  }
}
```

```js JavaScript
{
  editor: {
    assistant: {
      web_search: false,
    },
  },
}
```

The option can also be set for a collection, a file in a file collection or a Hugo index file. The most specific setting wins.

#### Turning It Off

Set `assistant` to `false` to remove the panel for everyone:

```yaml YAML
editor:
  assistant: false
```

```toml TOML
[editor]
assistant = false
```

```json JSON
{
  "editor": {
    "assistant": false
  }
}
```

```js JavaScript
{
  editor: {
    assistant: false,
  },
}
```

It can also be turned off, or back on with `true`, for a collection, a file in a file collection or a Hugo index file. The most specific setting wins.

Source: https://sveltiacms.app/docs/integrations/ai/assistant

---

## Custom AI Models

You can use AI models that Sveltia CMS doesn’t know about, such as a model behind a gateway, a local model or one released after your version of the CMS. There are two ways to add them:

| | [In the configuration](#adding-models-for-everyone) | [In the settings](#adding-your-own-models) |
| --- | --- | --- |
| Added by | A developer, with the `ai_providers` option | Any user, in the Settings dialog |
| Available to | Everyone who uses the CMS | Only the user who added it |
| Stored in | The CMS configuration | The browser’s local storage |
| Model options | All | The most common ones |

A custom model works with the AI features that use a language model, such as the AI Assistant and translation. It can’t be used to [generate images](https://sveltiacms.app/docs/integrations/ai/images#image-generation).

### Adding Models for Everyone

The `ai_providers` option adds models for everyone who uses the CMS. It follows the format of VS Code’s [`chatLanguageModels.json`](https://code.visualstudio.com/docs/agent-customization/model-providers), so you can copy a model configured for VS Code as is.

#### Custom Endpoints

A provider with the `customendpoint` vendor adds an endpoint compatible with one of these APIs. Select the API with the `apiType` option of the provider or of each model:

- `chat-completions` (default): OpenAI Chat Completions API, supported by most gateways and local runtimes such as [Ollama](https://ollama.com/), [LM Studio](https://lmstudio.ai/) and [vLLM](https://docs.vllm.ai/)
- `responses`: OpenAI Responses API
- `messages`: Anthropic Messages API

For example, this adds a local model running on Ollama and a model behind a gateway:

```yaml YAML
ai_providers:
  - vendor: customendpoint
    name: Ollama
    url: http://localhost:11434
    models:
      - id: llama3.1:8b
        name: Llama 3.1 8B
  - vendor: customendpoint
    name: My Gateway
    apiKey: ${input:gatewayKey}
    apiType: responses
    models:
      - id: my-model
        name: My Model
        url: https://gateway.example.com/v1/responses
        supportsReasoningEffort: [low, medium, high]
```

```toml TOML
[[ai_providers]]
vendor = "customendpoint"
name = "Ollama"
url = "http://localhost:11434"

[[ai_providers.models]]
id = "llama3.1:8b"
name = "Llama 3.1 8B"

[[ai_providers]]
vendor = "customendpoint"
name = "My Gateway"
apiKey = "${input:gatewayKey}"
apiType = "responses"

[[ai_providers.models]]
id = "my-model"
name = "My Model"
url = "https://gateway.example.com/v1/responses"
supportsReasoningEffort = ["low", "medium", "high"]
```

```json JSON
{
  "ai_providers": [
    {
      "vendor": "customendpoint",
      "name": "Ollama",
      "url": "http://localhost:11434",
      "models": [
        {
          "id": "llama3.1:8b",
          "name": "Llama 3.1 8B"
        }
      ]
    },
    {
      "vendor": "customendpoint",
      "name": "My Gateway",
      "apiKey": "${input:gatewayKey}",
      "apiType": "responses",
      "models": [
        {
          "id": "my-model",
          "name": "My Model",
          "url": "https://gateway.example.com/v1/responses",
          "supportsReasoningEffort": ["low", "medium", "high"]
        }
      ]
    }
  ]
}
```

```js JavaScript
{
  ai_providers: [
    {
      vendor: "customendpoint",
      name: "Ollama",
      url: "http://localhost:11434",
      models: [
        {
          id: "llama3.1:8b",
          name: "Llama 3.1 8B",
        },
      ],
    },
    {
      vendor: "customendpoint",
      name: "My Gateway",
      apiKey: "${input:gatewayKey}",
      apiType: "responses",
      models: [
        {
          id: "my-model",
          name: "My Model",
          url: "https://gateway.example.com/v1/responses",
          supportsReasoningEffort: ["low", "medium", "high"],
        },
      ],
    },
  ],
}
```

The endpoint also has to [allow requests from the CMS](#allowing-requests-from-the-cms).

#### Provider Options

A custom endpoint takes these options:

| Option | Default | Description |
| --- | --- | --- |
| `vendor` | Required | `customendpoint`. |
| `name` | Required | Display name of the provider. It has to be unique. |
| `models` | Required | List of [models](#model-options). |
| `url` | — | Endpoint URL for models without a `url` of their own. |
| `apiType` | `chat-completions` | API type for models without an `apiType` of their own. |
| `apiKey` | — | Whether the provider takes an [API key](#api-keys), written as an input variable. |

Unlike VS Code, Sveltia CMS doesn’t discover models from the provider’s `url`, so list them all in `models`. The first model is used by default unless a user picks another one, so put the one you recommend first.

#### Model Options

| Option | Default | Description |
| --- | --- | --- |
| `id` | Required | Model identifier sent to the API, e.g. `llama3.1:8b`. |
| `name` | The `id` value | Display name shown in the model pickers. |
| `url` | The provider’s `url` | [Endpoint URL](#endpoint-urls). Required if the provider has no `url`. |
| `apiType` | The provider’s `apiType` | API type of the endpoint. If the provider has none either, it’s taken from the end of the `url`, if possible. |
| `maxInputTokens` | — | Maximum number of input tokens the model accepts. Used to decide how much of an entry the AI Assistant sends. See [Token Limits](#token-limits). |
| `contextWindow` | — | Total number of input and output tokens the model can handle. If `maxInputTokens` isn’t set, this minus `maxOutputTokens` is used instead. |
| `maxOutputTokens` | — | Maximum number of output tokens the model generates. A request asks for 16,000 tokens at most, but the AI Assistant can ask for more to rewrite a long value. See [Token Limits](#token-limits). |
| `thinking` | `false` | Whether the model thinks before answering. |
| `toolCalling` | `true` | Whether the model can call tools. Set it to `false` for a model that can’t, so that [web search](https://sveltiacms.app/docs/integrations/ai/assistant#searching-the-web) isn’t used with it. |
| `vision` | `false` | Whether the model accepts images. Needed to [describe images](https://sveltiacms.app/docs/integrations/ai/images#image-description) and to read images [attached to a chat](https://sveltiacms.app/docs/integrations/ai/assistant#attaching-files). |
| `supportsReasoningEffort` | — | List of reasoning effort levels the model accepts, e.g. `[low, medium, high]`. Without it, no reasoning effort is sent. |
| `reasoningEffortFormat` | The model’s API type | API type whose format is used to send the reasoning effort. |
| `modelOptions` | — | Object with request parameters sent with every request, such as `temperature`. |
| `requestHeaders` | — | Object with additional HTTP headers sent with every request. `${apiKey}` in a value is replaced with the API key. |

The other options VS Code uses for its agent, such as `editTools` and `streaming`, are accepted but ignored.

##### Token Limits

By default, the AI Assistant cuts a value short at 20,000 characters. If a model has a large context window, set both its input and output limits so the assistant can read and change [longer values](https://sveltiacms.app/docs/integrations/ai/assistant#long-values):

```yaml YAML
ai_providers:
  - vendor: customendpoint
    name: My Gateway
    url: https://gateway.example.com
    apiKey: ${input:gatewayKey}
    models:
      - id: my-large-model
        maxInputTokens: 1000000
        maxOutputTokens: 64000
```

```toml TOML
[[ai_providers]]
vendor = "customendpoint"
name = "My Gateway"
url = "https://gateway.example.com"
apiKey = "${input:gatewayKey}"

[[ai_providers.models]]
id = "my-large-model"
maxInputTokens = 1000000
maxOutputTokens = 64000
```

```json JSON
{
  "ai_providers": [
    {
      "vendor": "customendpoint",
      "name": "My Gateway",
      "url": "https://gateway.example.com",
      "apiKey": "${input:gatewayKey}",
      "models": [
        {
          "id": "my-large-model",
          "maxInputTokens": 1000000,
          "maxOutputTokens": 64000
        }
      ]
    }
  ]
}
```

```js JavaScript
{
  ai_providers: [
    {
      vendor: "customendpoint",
      name: "My Gateway",
      url: "https://gateway.example.com",
      apiKey: "${input:gatewayKey}",
      models: [
        {
          id: "my-large-model",
          maxInputTokens: 1000000,
          maxOutputTokens: 64000,
        },
      ],
    },
  ],
}
```

You can use `contextWindow` instead of `maxInputTokens`. If only the input limit is set, more of the entry is sent in total, but a single value is still cut short at 20,000 characters.

##### Endpoint URLs

A `url` is either the full endpoint or a base URL that the API path is appended to. For example, `http://localhost:11434` becomes `http://localhost:11434/v1/chat/completions` with the Chat Completions API.

#### API Keys

The `apiKey` option tells whether the provider takes an API key:

- Write it as an input variable like `${input:gatewayKey}`. Each user then enters their own key in the AI panel of the Settings dialog, and the key is stored in the browser.
- A key written in the configuration file would be visible to anyone who can read the file, so it’s ignored.
- Without the `apiKey` option, no key is sent, which suits a local model.

A saved key is tied to the hosts of the provider’s endpoints. If you point a model to another host, users need to enter the key again, so it’s never sent to a server it wasn’t meant for.

#### Built-In Providers

A provider with a built-in vendor (`anthropic`, `deepseek`, `gemini`, `mistral` or `openai`) adds its `models` to the ones Sveltia CMS knows. This is handy when a new model is released.

Such a model always uses the provider’s own endpoint, so a user’s API key for the provider is never sent anywhere else. Its `url`, `apiType`, `reasoningEffortFormat` and `requestHeaders` options are ignored, with a warning. To route requests through a proxy, use a `customendpoint` provider instead.

For example, this adds a hypothetical future model:

```yaml YAML
ai_providers:
  - vendor: anthropic
    models:
      - id: claude-haiku-6-0
        name: Claude Haiku 6.0
        thinking: true
```

```toml TOML
[[ai_providers]]
vendor = "anthropic"

[[ai_providers.models]]
id = "claude-haiku-6-0"
name = "Claude Haiku 6.0"
thinking = true
```

```json JSON
{
  "ai_providers": [
    {
      "vendor": "anthropic",
      "models": [
        {
          "id": "claude-haiku-6-0",
          "name": "Claude Haiku 6.0",
          "thinking": true
        }
      ]
    }
  ]
}
```

```js JavaScript
{
  ai_providers: [
    {
      vendor: "anthropic",
      models: [
        {
          id: "claude-haiku-6-0",
          name: "Claude Haiku 6.0",
          thinking: true,
        },
      ],
    },
  ],
}
```

### Adding Your Own Models

Users can add models of their own in the AI panel of the Settings dialog, without any change to the CMS configuration. This is useful for an open source project, where each contributor may want to use a different service, or a model served on their own computer by [Ollama](https://ollama.com/) or [LM Studio](https://lmstudio.ai/).

To add a model:

1.  Open the AI panel of the Settings dialog and click **Add Model** in the Your Own Models section.
1.  Select the provider: a built-in one, a custom endpoint you added earlier or **New Custom Endpoint**.
1.  For a new custom endpoint, enter a name and the endpoint URL, and optionally the API type and an API key. You can leave the URL empty if you give each model its own. Click **Next**.
1.  Enter the model ID, and optionally a display name, an endpoint URL and API type for this model only, the maximum input and output tokens, and whether the model accepts images or thinks before answering. Click **Save**.

The model then appears in the model pickers for translation, image descriptions and the other AI features, just like a model added with the `ai_providers` option. The models, and the API key you entered, are stored in the browser’s local storage only. Use the buttons on each row to edit or delete a model. Deleting the last model of a custom endpoint removes the endpoint and its API key.

#### Good to Know

- A model added to a built-in provider, e.g. one released after your version of Sveltia CMS, always uses the provider’s own endpoint, so your API key is never sent anywhere else.
- A custom endpoint can’t share its name with a built-in provider or a provider in the `ai_providers` option.
- The API key is tied to the origin of the endpoint. If you change the endpoint URL, the key moves along with it.
- For a custom endpoint, the server has to [allow requests from the CMS](#allowing-requests-from-the-cms).
- Options such as `requestHeaders`, `modelOptions`, `supportsReasoningEffort` and `toolCalling` aren’t available in the form. [Add the model in the configuration](#adding-models-for-everyone) to use them.

### Allowing Requests from the CMS

Sveltia CMS calls a custom endpoint straight from the browser, so the endpoint has to allow [cross-origin requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) (CORS) from your CMS. Otherwise, it fails in the CMS even if it works with `curl`. It has to allow:

- the origin of your CMS, e.g. `https://example.com`
- the `POST` method
- the `Content-Type` header
- the `Authorization` header, or `x-api-key` with the Messages API
- any header you add with `requestHeaders`

For Ollama, set the [`OLLAMA_ORIGINS`](https://docs.ollama.com/faq#how-can-i-allow-additional-web-origins-to-access-ollama) environment variable to the origin of your CMS.

If your site uses a [Content Security Policy](https://sveltiacms.app/docs/security/csp) (CSP), allow the endpoint there as well. Chrome may also ask for permission before an HTTPS site can reach `localhost`.

Source: https://sveltiacms.app/docs/integrations/ai/custom-models

---

## AI Images

Sveltia CMS can use AI models to work with images in two ways:

- [Image Description](#image-description): writes the alternative text and description of an image, suggests tags and finds the focal point.
- [Image Generation](#image-generation): creates an image from a description.

### Requirements

You need an API key for an AI provider, unless an admin has shared one through [Sveltia CMS Additions](https://sveltiacms.app/docs/additions/administration#credentials). It’s the same key as the one used for other AI features such as [translation](https://sveltiacms.app/docs/integrations/ai/translation).

See [AI Services](https://sveltiacms.app/docs/integrations/ai#getting-an-api-key) for how to get a key and [where it’s stored](https://sveltiacms.app/docs/integrations/ai#managing-api-keys).

#### CSP

If your site uses a Content Security Policy (CSP), you may need to update it to allow requests to the AI providers. See the [CSP documentation](https://sveltiacms.app/docs/security/csp) for more details.

### Image Description

An AI model can look at an image and generate the following:

- Alternative text
- A description
- Up to five tags, which are added to the existing ones
- The [focal point](https://sveltiacms.app/docs/media/internal/metadata#image-focal-point)

Click the Generate button, which has a sparkle icon, next to the label of the item you want. The result replaces the current text or focal point, and you can edit it before saving. If you change the item yourself while waiting, your change is kept and the result is ignored.

The button is available in these places:

- **The [Edit Metadata dialog](https://sveltiacms.app/docs/media/internal/metadata#generating-metadata-with-ai) of an image**, whenever the `metadata` option is enabled. The text is written in all the site’s languages at once.
- **The [Image](https://sveltiacms.app/docs/fields/image#generating-properties-with-ai) and [RichText](https://sveltiacms.app/docs/fields/richtext#image-fields) fields**, for each image property with the `use_ai` option. The text is written in the language of the locale you’re editing. Tags aren’t available here.

In the Edit Metadata dialog, the **Generate All with AI** button fills in everything that’s still empty and leaves the rest as it is. It sends the image only once, so it uses fewer tokens than generating the items one by one.

AI can make mistakes, so check the result before publishing. That matters most for alternative text, which people rely on when they can’t see the image.

#### Choosing a Model

Pick a model under **Default Model for Images** in the Assets panel of the Settings dialog. Until you do, the CMS uses the smallest model of the first provider it has an API key for. If there’s no key yet, it asks for one when you click the button.

All the [built-in models](https://sveltiacms.app/docs/integrations/ai#supported-models) can describe images except DeepSeek V4 Pro. A model you add needs the [`vision`](https://sveltiacms.app/docs/integrations/ai/custom-models#model-options) option.

#### What Is Sent

Nothing is sent until someone clicks a Generate button. The CMS then sends the provider:

- A copy of the image, scaled down to fit within 1024 × 1024 pixels. It doesn’t include Exif metadata, such as the location of a photo.
- For tags, the names of the tags to choose from.

Nothing else from the entry is sent. The provider charges the owner of the API key for each request.

#### Limitations

- An image on another site can only be used if that site allows cross-origin requests.
- Without [i18n support](https://sveltiacms.app/docs/i18n), the CMS doesn’t know the language of your site, so the text is written in the language of the user interface.

### Image Generation

An AI model can create an image from a description you write. It’s one of the options for [creating an image](https://sveltiacms.app/docs/ui/image-creation) without a file, along with QR codes, photos and screenshots.

The option is offered in the Select Image dialog and the Asset Library. See [Creating Images](https://sveltiacms.app/docs/ui/image-creation#ai) for how to use it.

#### Supported Models

The following models are available:

- Google: [Nano Banana 2 Lite and Nano Banana 3](https://aistudio.google.com/docs/image-generation)
- OpenAI: [GPT-Image-2.6 Flare and GPT-Image-2.6 Sunburst](https://developers.openai.com/api/docs/guides/image-generation)

Custom endpoints and models added with the [`ai_providers`](https://sveltiacms.app/docs/integrations/ai/custom-models#adding-models-for-everyone) option can’t be used to generate images.

#### Things to Keep in Mind

- **Cost:** The provider charges the owner of the API key for each image. Gemini’s free tier doesn’t include image generation.
- **Shared keys:** If an admin has shared an API key through [Sveltia CMS Additions](https://sveltiacms.app/docs/additions/administration#credentials), everyone who signs in can generate images with it. To prevent that, [turn off image generation](#turning-off-image-generation).
- **Verification:** OpenAI may require you to [verify your organization](https://help.openai.com/en/articles/10910291-api-organization-verification) before you can use its image models.
- **Safety filters:** The provider may refuse a description or an image it considers unsafe. Change the description and try again.
- **Privacy:** The description is sent directly from the browser to the provider.

#### Turning Off Image Generation

Leave out `ai` from the `methods` of the `image_creation` option. See [Choosing the Methods](https://sveltiacms.app/docs/ui/image-creation#choosing-the-methods) for an example.

Source: https://sveltiacms.app/docs/integrations/ai/images

---

## Translation Services

Sveltia CMS comes with a handy translation API integration for enhanced [i18n support](https://sveltiacms.app/docs/i18n). With the help of AI, any text field can be translated from another locale without leaving the Content Editor, making it easier to manage multilingual content.

### Supported Services

Currently, the following services are supported:

- Neural Machine Translation (NMT)
  - Google: [Cloud Translation](https://cloud.google.com/translate)
- Large Language Models (LLMs)
  - Models from Anthropic, DeepSeek, Google, Mistral AI and OpenAI
  - Any other compatible model, such as a gateway or a local model

See [AI Services](https://sveltiacms.app/docs/integrations/ai) for the list of supported LLMs and how to set them up.

You can pick any service or model as the default translation service in the Settings dialog. The smallest model of each provider is selected by default: it’s the fastest and the cheapest, and it’s good enough for most translations.

Every LLM is asked to reason as little as it can, since translation doesn’t benefit much from reasoning.

**Future Plans**

Earlier versions of Sveltia CMS included DeepL integration, but we had to disable it [due to an API limitation](https://github.com/sveltia/sveltia-cms/issues/437). It may be reintroduced in the future when we find a suitable workaround. Support for a CORS proxy is being considered.

More translation services may be added in the future.

### Choosing a Service

A few notes to help you choose a service:

- NMT is specialized for translations, while LLMs are more general-purpose.
- NMT is fast, while LLMs may produce more natural, context-aware translations.
- Google Cloud Translation is free up to 500,000 characters per month. For LLMs, see [Choosing a Provider](https://sveltiacms.app/docs/integrations/ai#choosing-a-provider) for the cost and other considerations.

### Requirements

You need to enable [i18n support](https://sveltiacms.app/docs/i18n) in the configuration file with multiple locales to use the translation feature.

You also need an API key for the translation service of your choice:

- Google Cloud Translation:
  1.  Sign in or sign up for [Google Cloud](https://cloud.google.com/) and create a new project.
  1.  Enable the [Cloud Translation API](https://console.cloud.google.com/apis/library/translate.googleapis.com).
  1.  Create a [new API key](https://console.cloud.google.com/apis/api/translate.googleapis.com/credentials) and copy it.
- LLMs: See [Getting an API Key](https://sveltiacms.app/docs/integrations/ai#getting-an-api-key). A [custom model](https://sveltiacms.app/docs/integrations/ai/custom-models#api-keys) may not need a key at all.

#### CSP

If your site uses a Content Security Policy (CSP), you may need to update it to allow requests to translation service providers. See the [CSP documentation](https://sveltiacms.app/docs/security/csp) for more details.

### Using the Translation Feature

1. Create a new API key for the translation service of your choice, as described above.
1. Open an entry in Sveltia CMS.
1. Click the Translation button on the pane header or each field, right next to the 3-dot menu.
1. Select a translation service or model from the dropdown menu and paste an API key when prompted. A pasted key is used right away. If you type it instead, click OK once it’s complete. A custom AI provider that takes no key translates without asking.
1. The field(s) will be automatically translated.

Note that the Translation button on the pane header only translates empty fields, while in-field Translation buttons override any filled text.

A few limitations apply:

- Google Cloud Translation isn’t available for a locale written in a script other than the language’s usual one, such as `sr-Latn` (Serbian in the Latin script). The service would return the text in the usual script instead.
  - The script can also be implied by the region. `sr-ME` (Serbian in Montenegro) is written in the Latin script, so it isn’t available either.
  - `pa-PK` (Punjabi in Pakistan) is translated into the Arabic script, which the service supports for Punjabi.
- An LLM can only return a limited amount of text at once. If the translation of a long text is cut off at that limit, it fails with an error rather than leaving a partial translation in the field. Try translating fields one at a time in that case.

API keys can also be provided in the Settings dialog, where the default translation service can be changed as well. API keys are stored securely in the browser’s local storage, so users don’t need to enter them every time.

If your CMS instance is used by multiple users, each of them needs an API key. See [Managing API Keys](https://sveltiacms.app/docs/integrations/ai#managing-api-keys) for the options.

### Excluding Text from Translation

If you don’t want some text to be translated, use the HTML [`translate`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/translate) attribute or [`notranslate`](https://developers.google.com/search/blog/2008/10/helping-you-break-language-barrier) class:

```html
<div translate="no">...</div>
```

```html
<span class="notranslate">...</span>
```

For LLMs, you can also use the `notranslate` comment to exclude specific parts of Markdown content from translation:

```html
<!-- notranslate -->...<!-- /notranslate -->
```

```html
{/* notranslate */}...{/* /notranslate */}
```

Source: https://sveltiacms.app/docs/integrations/ai/translation
