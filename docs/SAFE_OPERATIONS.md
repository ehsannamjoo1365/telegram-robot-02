# Safe Operations Checklist

This checklist applies to the owner-controlled notification bot. It does not authorize unsolicited messaging or a production deployment.

## Before starting the bot
- [ ] Set `BOT_TOKEN` and numeric `OWNER_ID` through the host's secret manager or environment; never commit real values.
- [ ] If `BOT_USERNAME` is set, confirm it matches the token's bot username.
- [ ] Confirm the process uses a persistent volume for `BOT_STATE_FILE` (default: `data/state.json`).
- [ ] Restrict write access to the state file and its parent directory to the bot service account.
- [ ] Verify the owner can inspect and remove registered destinations.

## Before sending a notification
- [ ] Confirm every destination was explicitly registered by the owner.
- [ ] Review the destination list with `/destinations`.
- [ ] Send only after the owner invokes `/notify` in the private owner chat.
- [ ] Do not add recipients from scraped lists, public groups, or third-party exports.

## Recovery and release
- [ ] Back up the persistent state volume before changing hosting or rebuilding containers.
- [ ] Run `python -m py_compile bot.py` and `python -m unittest discover -s tests -v`.
- [ ] Review the GitHub Actions `Python checks` result for the exact commit.
- [ ] Do not deploy or rotate a live token until the owner has confirmed the target host and the secret has been installed securely.

## Current limitations
The repository README describes a long-polling process that needs an always-on host. This checklist does not provision hosting, validate a live Telegram token, or prove that a bot is running.
