# Claude Code and Codex Telegram notifications

This project sends you a Telegram message when Claude Code or Codex CLI finishes a turn.

Claude Code already exposes the events we need through its `Notification` hook.

`idle_prompt` fires about a minute after a turn finishes if you have not typed anything since. `permission_prompt` fires when a tool is waiting for approval, and also when Claude Code shows the dialog asking you to choose between answer options. The payload is the same in both cases, so the hook looks into the session transcript: if the pending tool call is `AskUserQuestion`, the event is forwarded as `question` instead of `permission`.

Codex CLI runs the notifier through its `notify` setting. It sends a notification after each completed turn.

Both clients forward events through the same Yandex Cloud Function.

```text
Claude Code / Codex CLI -> hooks/cc_tg_notify.py -> Cloud Function -> Telegram
```

The notifier sends the event, project, Git branch and a preview of the last prompt. Claude Code supplies the prompt through its local transcript, and Codex supplies it in the notification payload.

The function includes the client name in the message.

```text
Claude Code · my-project · feature/notifications
Finished responding, waiting for you

> add tests
```

The assistant response stays on your machine.

Messages are sent through `api.telegram.org` by default.

If Telegram is not reachable from the cloud environment, you can point the function to a self-hosted [telegram-bot-api](https://github.com/tdlib/telegram-bot-api) server instead. Both use the same Bot API, so switching only requires environment variables.

## Setup

See [docs/setup.md](docs/setup.md).

It covers deploying the Cloud Function and configuring Claude Code or Codex CLI.

## Tests

```bash
python3 -m unittest discover -s tests
```

The project has no external dependencies and the tests do not use the network. Both the hook and the Cloud Function use only the Python standard library.

## License

MIT
