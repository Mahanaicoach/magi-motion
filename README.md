# MAGI Motion

A free Claude skill that turns one sentence and your brand assets into a studio-quality motion graphic, generated with the MAGI-2 video model through the Higgsfield connector.

A bare prompt like "make a motion graphic for my brand" gives generic video. This skill makes Claude write a real animation brief first: timed beats, exact hex colours, one camera move, a few words of on-screen text. It shows you the brief, waits for your go-ahead, then generates.

## Install

1. **Connect Higgsfield to Claude.** Open [higgsfield.ai/mcp](https://higgsfield.ai/mcp), click **Add Higgsfield to Claude**, then **Connect**. In a Claude chat, open **+ → Connectors** and check Higgsfield is switched on.
2. **Download the skill.** Get [`magi-motion-skill.zip`](https://github.com/Mahanaicoach/magi-motion/releases/latest/download/magi-motion-skill.zip). Do not unzip it.
3. **Upload it to Claude.** Open **Settings → Capabilities → Skills**, upload the zip and switch the skill on.

Using Claude Code instead? Copy the `magi-motion` folder into `~/.claude/skills/`.

## Use

Attach your logo, product photos or screenshots, then describe the idea:

```
Make a 9:16, 8-second motion graphic for my brand [brand name] using the attached logo.
It should show [what you're promoting] with the line "[up to six words]".
Use MAGI-2 via Higgsfield.
```

Claude replies with a motion brief. Change anything you like, then tell it to generate.

## Styles

| Style | Use it for |
|---|---|
| Kinetic type | A message, a quote, a launch line |
| UI assemble | An app, a dashboard, a metric |
| Product burst | A physical product or device |
| 3D object | A hero object or abstract brand shape |
| Logo reveal | An intro, an outro, a brand sting |
| UGC ad | A person using your product, phone-shot look |

The recipe for each style is in [`magi-motion/references/styles.md`](magi-motion/references/styles.md).

## Good to know

- Higgsfield has a free trial. After it, generations use paid credits.
- MAGI-2 outputs 1080p only, 4 to 30 seconds, and renders slower than most video models.
- Video models misspell long text. Keep on-screen text to six words; three is safer.
- For an exact logo, ask the skill to use your logo file as the final frame.
- Skills are not available on every Claude plan.
- This is an independent skill. It is not made or endorsed by Higgsfield, Sand AI or Anthropic.

## License

MIT. Made by [@mahanaicoach](https://instagram.com/mahanaicoach).
