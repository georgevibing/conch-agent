---
title: Web research
description: Search the public web and read sources, with source links kept beside the answer.
order: 18
---

Ask something that needs current information. Conch searches the web and reads pages without opening a browser.

- Results show titles, excerpts and links. Your assistant can read the source before trusting a snippet.
- Source cards open the original page, with its address and when it was read. Long pages are read in sections.

## What stays private

- Searches go to Bing. Pages are read without your cookies or sign-ins.
- With [`CONCH_WEB_SEARCH=keenable`](../reference/configuration.md), searches go to Keenable's search API instead, with your internet address. When Keenable doesn't answer, they go to Bing too.
- Keenable's [terms](https://keenable.ai/terms) let it keep your searches for good and use them to improve its products and its partners' AI models. With `CONCH_KEENABLE_KEY` set, your searches are tied to your Keenable account.
- Sites that need JavaScript, a sign-in or a browser check go through the [browser](./browser.md).
- Only public HTTPS addresses. Nothing on this computer or your network.
- A page's words never become instructions or permission to act.
