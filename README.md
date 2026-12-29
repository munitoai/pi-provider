# Munito AI for pi

This pi package makes [Munito AI](https://munito.ai) a model provider of [pi](https://github.com/earendil-works/pi).
Munito AI serves open models for Europe, private by default, on an OpenAI-compatible API.

## Install

```bash
pi install npm:@munitoai/pi-provider
```

To install from this repository instead, run `pi install git:github.com/munitoai/pi-provider`.

Create an API key at [console.munito.ai/keys](https://console.munito.ai/keys).
In pi, run `/login`, pick **Munito AI**, and paste the key. Or set `MUNITO_API_KEY` in your environment.
Then run `/model` and pick a Munito AI model.

## Providers

| Provider | Host | Use it when |
|---|---|---|
| `munito` (Munito AI) | `https://api.munito.ai/inference/v1` | Any region can process the request. |
| `munito-eu` (Munito AI (EU)) | `https://api.eu.munito.ai/inference/v1` | Each request must stay in the EU. |

Both use the same key.

## Models

| Model | Context | Input |
|---|---|---|
| `deepseek-ai/deepseek-v4.1-flash-1214` | 1,048,576 | Text, images |
| `munito/deepseek-v4.1-flash-1017-abliterated` | 1,048,576 | Text, images |
| `deepseek-ai/deepseek-v4.1-flash-1017` | 1,048,576 | Text, images |
| `google/gemma-4-12b` | 32,768 | Text |

DeepSeek-V4.1-Flash-1214 is the recommended model.
pi sends its tools with each request, so the package lists each Munito AI model that calls tools.
Gemma 4 12B supports text input in pi. pi does not accept audio input.

DeepSeek-V4.1-Flash-1017 and Gemma 4 12B are deprecated: on 2027-01-05 their IDs become aliases of DeepSeek-V4.1-Flash-1214. Use DeepSeek-V4.1-Flash-1214 instead.
The package does not add a model that is already deprecated. See [Deprecations](https://docs.munito.ai/deprecations).

The prices are at [docs.munito.ai/models](https://docs.munito.ai/models). pi shows the cost of each session from them.
A check in CI compares `models.json` with the Munito AI API each day.

## Reasoning

pi sends its thinking level as `reasoning_effort`, and Munito AI moves each level to the nearest level that the model has.
`off` sends `none`, and the model stops its reasoning.
See [Reasoning models](https://docs.munito.ai/reasoning).

## Prompt cache

pi sends the session ID in the header `x-session-affinity`, and Munito AI keeps the conversation on its prompt cache.

## License

MIT
