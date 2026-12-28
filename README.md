# An !rtp command for your stream chat

[SlotAudit](https://slotaudit.com) counts slot rounds in the studios' free demos and publishes every counted round: 2,184,000 rounds on 28 slots. This is its chat command for Kick, Twitch and YouTube. Paste one line in your chat bot; from then on a viewer types `!rtp` and the name of a slot, and the bot answers with its RTP, its max win and, for a slot SlotAudit counted, what that count gave back. Free, no account.

**Copy buttons, and a box to try a slot: https://slotaudit.com/tools/chat-command**

```text
viewer    !rtp gates 1000
your bot  Gates of Olympus 1000 (Pragmatic Play): RTP 96.50%, also made in 95.00% and 94.00%, the casino picks. Max win 15,000x. SlotAudit counted 50,000 demo spins: 93.35% back, range 84-104%. slotaudit.com/games/gates-of-olympus-1000
```

## The line for your bot

The bot must be a moderator in your chat, or the platform can hold back an answer with a link in it.

### BotRix (Kick, Twitch, YouTube)

Type this in your chat as a moderator. Keep the backticks: BotRix wants them around the answer. ([manual](https://botrix.live/docs))

```text
!addcom !rtp `fetch[https://slotaudit.com/chat/rtp?q=$(urlencode $(optionalvariable))]`
```

### KickBot (Kick)

Open Custom commands on the KickBot dashboard, add a command and paste this as the reply. ([manual](https://docs.kickbot.com/dashboard/chat-bot/custom-command-variables))

```text
{{request("https://slotaudit.com/chat/rtp?format=json&q={{param}}").text}}
```

### Kicklet (Kick)

Make a command with the type Advanced Script and paste this as the script. ([manual](https://kicklet.app/docs/code/external-services))

```text
async.messages.send(http.getText("https://slotaudit.com/chat/rtp?q=" + encodeURIComponent(args.join(" "))));
```

### Nightbot (Twitch, YouTube)

Type this in your chat as a moderator. Nightbot does not run on Kick. ([manual](https://docs.nightbot.tv/variables/urlfetch))

```text
!commands add !rtp $(urlfetch https://slotaudit.com/chat/rtp?q=$(querystring))
```

### StreamElements (Twitch, YouTube, Kick)

Type this in your chat as a moderator. ([manual](https://docs.streamelements.com/chatbot/variables/customapi))

```text
!command add !rtp $(customapi https://slotaudit.com/chat/rtp?q=$(queryescape ${1:}))
```

### Fossabot (Twitch, Kick)

Add a command on the Fossabot dashboard and paste this as the response. ([manual](https://fossabot.com/docs/variables/customapi))

```text
$(customapi https://slotaudit.com/chat/rtp?q=$(querystring))
```

These lines follow each bot's own manual, read on 25 December 2026. Not every line has been seen at work in a live chat. If yours shows an error, open an issue here and name the bot.

## !bonus and !buy

Write `bonus` or `buy` wherever the line says `rtp`.

- `!bonus`: how often the free spins come
- `!buy`: what a bonus buy costs, and what a thousand of them paid back where SlotAudit bought them

## Good to know

- **It does not say which RTP a casino runs.** It gives the versions the studio lists. Which one a casino runs stands in the help screen of the game at that casino.
- **A figure is no forecast.** No slot is ever due.
- **No link in the answer:** put `&link=0` behind the address.
- **For an overlay or an app:** `https://slotaudit.com/chat/rtp?format=json&q=sweet%20bonanza` gives the line, the slot it found and the address of its data file. Keep an answer for an hour, and put "figures: slotaudit.com" where people can read it.

What the command knows, and what it answers when it knows nothing: https://slotaudit.com/tools/chat-command. How the rounds are counted: https://slotaudit.com/methodology. 18+.
