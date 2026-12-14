# OpenClaw with Tokenlane

[Deutsch](de.md) · [Configuration](tokenlane.json)

For [Tokenlane business accounts](https://tokenlane.de/). Use an isolated OpenClaw profile first. Create an inference key with a spending cap in your workspace and supply it as `TOKENLANE_API_KEY` to the process running OpenClaw. Keep the actual key out of JSON, source control and chat.

1. For a fresh profile save [tokenlane.json](tokenlane.json) as its `openclaw.json`. In an existing profile, back up your config and merge just `models.providers.tokenlane`. Preserve the other providers. If you have an agent allowlist, include the full model reference below.
2. Run `openclaw config validate` and `openclaw models list --provider tokenlane` with that profile. Restart any running gateway after changing its environment.
3. Test one local turn without sending a message to another channel:

```sh
openclaw agent --local --session-id sample-test \
  --model tokenlane/deepseek/deepseek-v4.1-flash-1017 \
  --message 'Synthetic project update: build complete, owner Dev Team, release code amber314. Only return the release code.'
```

Expect `amber314`. The first prefix selects the OpenClaw provider. The rest is the exact Tokenlane model ID. To switch, add a second model from the [catalog](https://api.tokenlane.de/v1/models) with its own limits and modalities, then change `--model`. The example uses a conservative context and output cap. Prices are illustrative USD estimates per million tokens from December 2026. Tokenlane bills in EUR.

For a missing key, check the environment of the running process. For an unknown model check both the local list and the workspace rules. A key can restrict eligible providers, countries and budgets. [Gateway plugins](https://tokenlane.de/docs/guides/plugins) use their defaults. The example enables no additional services.

Local mode runs the agent on your machine, while inference sends context to Tokenlane. Check session files, tools and messaging integrations separately. The selected route's processing location only applies to that route.

To undo, restore your previous config and environment, restart the gateway and revoke the test key. Tested with OpenClaw 2026.6.35.
