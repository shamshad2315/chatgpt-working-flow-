# How ChatGPT Works: A Step-by-Step Walkthrough

**Try the interactive 3D demo:** `https://<username>.github.io/chatgpt-working-flow/` (replace `<username>`)

This explains how ChatGPT-style models work in general. OpenAI does not publish every internal detail, and the numbers below are made up for illustration.

## The diagram

```mermaid
flowchart TD
    A[You type a message] --> B[Tokenizer: text to token IDs]
    B --> C[Embeddings: IDs to vectors]
    C --> D[Transformer layers with attention]
    D --> E[Probabilities for the next token]
    E --> F[Pick one token]
    F -->|not finished: add it and repeat| D
    F -->|finished| G[Tokens to text]
    G --> H[You read the reply]
```

## Demo: "The sky is"

Click each step to open it.

<details><summary><b>1. Your message</b></summary>

You type `The sky is`. In a chat app, instructions and earlier messages are usually sent along with it, so the model can follow the conversation.
</details>

<details><summary><b>2. Tokenizer</b></summary>

The text is cut into tokens (words or parts of words): `The` `·sky` `·is`. Each token has an ID number.
</details>

<details><summary><b>3. Embeddings</b></summary>

Each ID becomes a long list of numbers (a vector). Position information is included so word order matters.
</details>

<details><summary><b>4. Attention (Transformer)</b></summary>

Each token looks at the tokens before it. Here `is` pays attention to `sky` to work out what is being described. This happens across many layers.
</details>

<details><summary><b>5. Next-token probabilities</b></summary>

| Next token | Example chance |
|---|---|
| blue | 70% |
| clear | 15% |
| dark | 10% |
| other | 5% |
</details>

<details><summary><b>6. Pick and repeat</b></summary>

One token is chosen, for example `blue`. It is added to the text (`The sky is blue`) and the model runs again, until it produces a stop signal.
</details>

<details><summary><b>7. Reply</b></summary>

Tokens are turned back into text, usually shown to you bit by bit as they are generated.
</details>

## How was it trained?

1. **Pretraining:** learns to predict the next token from a very large amount of text.
2. **Fine-tuning:** learns from example conversations.
3. **Human feedback:** people rate answers, and the model is adjusted towards better ones.

## Good to know

- The model predicts likely text, so it can sometimes be wrong. Check important facts.
- The demo page is a simulation and is not connected to a real model.
