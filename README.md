# GenAI restaurant ordering chatbot

A conversational ordering assistant for an Indian restaurant, built in 2023 on OpenAI's Chat Completions API with a simple Panel web UI. It greets the customer, takes the order item by item (sizes and extras included), asks whether it is pickup or delivery, summarises the order and collects payment.

## How it works

The notebook [`Chatbot Indian restaurent.ipynb`](Chatbot%20Indian%20restaurent.ipynb) is built from a few pieces:

| Piece | Role |
| --- | --- |
| **System prompt** | Sets the bot's persona and rules, and holds the menu and prices as context |
| **Message history** | Every user and assistant turn is appended and sent back each time, so the bot remembers the order |
| **Roles** | `system` (behaviour), `user` (the customer) and `assistant` (the bot) |
| **Model and temperature** | `gpt-3.5-turbo` at temperature 0, so answers about the menu and prices stay consistent |
| **UI** | A [Panel](https://panel.holoviz.org/) chat widget in the notebook |

## Product notes

- **Prompt-as-spec**: the system prompt is the product requirement. Changing the menu, tone or upsell rules needs no code change.
- **State lives in the context window**: fine for a demo, but a production version would store the order as structured data rather than trusting the transcript.
- **Grounding**: the bot only knows the menu it is given, which limits invented items and prices.

## Run it

```sh
pip install openai panel jupyter
export OPENAI_API_KEY=...   # never commit your key
jupyter notebook "Chatbot Indian restaurent.ipynb"
```

The notebook uses the pre-1.0 `openai` Python SDK (`openai.ChatCompletion`). With current SDK versions, pin `openai<1.0` or port the calls to `client.chat.completions.create`. Replace the key placeholder in the notebook with `os.environ["OPENAI_API_KEY"]`.

**Tech:** Python, OpenAI API, Panel
