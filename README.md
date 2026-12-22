# SupaBird for Agent Zero

An [Agent Zero](https://github.com/agent0ai/agent-zero) plugin that adds the `supabird-api` skill, so your agent can work with your [SupaBird](https://supabird.io) account, your social media growth agent.

With it, Agent Zero can:

- list your social sets and connected networks,
- read drafts, scheduled and published posts, saved ideas, posting slots, analytics and the daily report,
- save drafts,
- generate post ideas and upload media,
- schedule posts to X, LinkedIn, Threads, Bluesky, Instagram, TikTok and Facebook Pages, after you say yes.

The skill tells the agent to prefer drafts and to ask you before it publishes, schedules or cancels anything. These are instructions to the model, not a technical block: the API key itself can post, so read what the agent proposes before you agree.

## Requirements

- A SupaBird **paid plan or free trial** (the [API](https://api.supabird.io/v1/docs) needs it). SupaBird is a paid app with no free plan.
- An API key: in SupaBird, **Profile → API & Apps**. It starts with `sb_live_` and is shown once.
- Generating ideas costs $0.01 per idea from your SupaBird account.

## Install

In Agent Zero, open **Plugins**, choose to install from Git and enter:

```
https://github.com/Farid18baku/a0-plugin-supabird
```

Then open **Settings → External Services → Secrets Management** and add:

```
SUPABIRD_API_KEY=sb_live_...
```

Don't paste the key into the chat.

## Use

Ask, for example:

- "Check my SupaBird connection."
- "Save this as a SupaBird draft for X and LinkedIn: ..."
- "What do I have scheduled in SupaBird this week?"

## What it contains

Only a skill: instructions and `curl` examples in [`skills/supabird-api/SKILL.md`](skills/supabird-api/SKILL.md). No code runs on install and nothing runs in the background. Requests go only to `api.supabird.io`.

## Remove

Delete the plugin in Agent Zero's Plugins screen, remove the `SUPABIRD_API_KEY` secret, and revoke the key in SupaBird under Profile → API & Apps.

## Links

[SupaBird](https://supabird.io) · [API docs](https://api.supabird.io/v1/docs) · [Privacy](https://supabird.io/privacy) · [Terms](https://supabird.io/terms)

## License

MIT
