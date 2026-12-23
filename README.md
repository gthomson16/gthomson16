# Graham Thomson

I built and run [VeraDial](https://veradial.com), an AI receptionist for small businesses. When a customer says a call never reached them, I trace it across providers, explain what happened and help them test the fix.

I’ve spent more than 18 years troubleshooting communications systems, including satellite networks at Telesat and fibre networks at the Toronto Transit Commission.

## Two problems I investigated

**Signed in, but still stuck in setup.** Customers who started in [ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6a61c3dd9f2081918c672e813fb7345e) could sign in but still see a setup prompt. With Codex, I found that only our website created a user profile. I added a recovery step after sign-in and verified that three simultaneous requests created exactly one profile.

[Watch the three-minute walkthrough](https://www.youtube.com/watch?v=anV3o_YWpeA)

**When should Codex stop retrying?** I used a local MCP server to reproduce a reconnect bug on macOS. Codex kept sending the same credentials after a 401 or 403, but recovered on the next attempt after a temporary 503. I [shared the timings and suggested regression tests](https://github.com/openai/codex/issues/70258#issuecomment-8010727805) with the Codex team.

[Try API Triage in your browser](https://gthomson16.github.io/api-triage/). Compare the two HTTP 429 examples to see when to wait and when to check your quota.

## [VeraDial on GitHub](https://github.com/VeraDial)

Our [agent skill](https://github.com/VeraDial/veradial-agent-skill) shows how to connect an AI assistant to a business phone line, look up missed calls and troubleshoot authorization errors.
