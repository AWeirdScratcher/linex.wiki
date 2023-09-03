# Basics: Basic Bot

> [!INFO]
> Please read the "Getting Started Guide" in order to learn more smoothly.

In this chapter, we'll learn how to make a simple LINE bot that is able to:

- Know its own name & profile
- Do something on startup
- Handle text messages
- Sending simple messages (in `str`)

In addition, you'll also learn:

- How to use `Client`
- Context & type hints

Without further ado, let's just get started!

First things first, we'll need to import the requisite module — linex. We'll be importing the following:

1. `Client`: Represents the LINE bot (most important)
2. `TextMessageContext`: The text message context for type hints.

```python
from linex import Client, TextMessageContext
```

Next up, let's define our client. The `Client` class represents our LINE Bot, and requires two key elements: the channel secret and the channel access token.

Those elements are like the bread and the hotdog. Without the bread, I cannot even consume the dawg 😱; without the hotdog, it's just some plain old bread, boring.

And that's channel secret and channel access token. They need to be there together to make the bot connect and talk!

```python
client = Client(
    "channel secret", # the bread
    "channel access token" # the dawwg
)
```

**WAIT!** But what if SOMEONE wants to steal MY hotdog???

Good question.

How can we even avoid it? I mean, if you're using online editors like [Replit](https://replit.com) that make your project publicly available, your channel secret and access token will ALSO be **publicy visible**.

But if you're working locally, it's basically fine — you can skip this part.

## Keeping Sensitive Data Safe

WHO DARE STEALS MY HOTDOG?!

That's no good. We don't want anyone from nowhere to steal our bot and do whatever they want.

That's when **environment variables** come in handy. Using environment variables is just like eating your hotdog in your own private room. No one can interrupt you or steal it from you.

But, hold on... I don't have a private room! I'm basically "roomless."

In that case, we need to *rent* one. And by renting, I mean setting environment variables.

If you're working on Replit, you can use the **Secrets** tab to store environment variables, in a cool way. Please set two keys:

- `LINEX_CHANNEL_SECRET`: Your channel secret.
- `LINEX_CHANNEL_ACCESS_TOKEN`: Your channel access token.

As for other linux-based environments:

```bash
export LINEX_CHANNEL_SECRET="channel secret"
export LINEX_CHANNEL_ACCESS_TOKEN="channel access token"
```

Now, change your code to the following, without adding channel secrets or channel access token:

```python
client = Client() # linex reads them for you
```

## Simple Handlers

With environment variables out of the way, let's get back to coding.

Let's talk about handlers. Handlers, or decorators, are used in LineX for handling events such as `ready`, `text` and many more.

To get started, let's make a simple handler for the `ready` event — it is called when the bot is ready.
