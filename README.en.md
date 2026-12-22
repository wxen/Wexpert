# Wexpert

English · [简体中文](README.zh.md) · [All languages](LANGUAGES.md)

Wexpert is a personal AI assistant that runs on your own computer. Choose which models to connect, follow a task as it unfolds and decide which instructions are worth keeping for next time.

**Project preview.** The screenshots show a development build with sample data. This repository does not yet offer source code or installers. Release terms are under review.

## A weekend in Kyoto

> Plan a car-free weekend in Kyoto. Keep it to three stops a day.

![A car-free weekend in Kyoto in the Chat draft field, ready to edit](docs/images/desktop-en.png)

In **Chat**, write your own request or edit an example. You can work on a draft without a model. The screenshot shows a sample setup. A new **Model pool** starts empty. Connect a model before you send the request with the up arrow.

Open **Activity** to check progress, find files or see which decisions are waiting for you.

## Keep the pace, change the destination

Kyoto is specific to this trip. A slower pace might be useful every weekend. If it is, give that preference a name and save it as a skill.

**Settings → Skills → New skill** · `weekend-plan`

**When to use this skill**

> When planning a weekend trip.

**Instructions**

> Group stops by day. Keep each day to three stops and include public transit.

![The skill editor with a name, a use case and the itinerary instructions](docs/images/skill-en.png)

Each time you save, **Allow agent access** turns off. To let the assistant use the skill, turn it on in the skill list. The assistant and its selected models can then read these instructions and any reference text you add. The skill grants no extra permissions. You can edit it again or export a copy.

## Where the work runs

The local workspace can run without a Wexpert account. A model or tool you connect may send data to its provider and may incur charges. Check the destination before sharing a document.

Which details would you reuse, and when should Wexpert ask first? Share a fictional example in [GitHub Issues](https://github.com/wxen/Wexpert/issues) or through the [Gitee project page](https://gitee.com/fruit-whisperer/wexpert). Please leave out private conversations, account details and keys.
