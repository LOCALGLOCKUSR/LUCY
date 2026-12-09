# Lucy skills

A **skill** teaches Lucy to spot something new: a page that asks for your ID card, a fake gift link on Discord, a keyword to watch on your server…

## How skills work
- A skill is a **data file** (triggers, conditions, actions), never code. Lucy's engine reads it; a skill cannot run code or reach the network by itself.
- Each skill **declares its permissions** (for example “read the text of the active page”), and you see them before you turn it on.
- Skills are **signed** by blckwall and checked by the extension before use.
- One format for the browser extension, the Discord bot and the Discord app.

## Roadmap
1. **Now — design.** The skill format is being written. It will be published here, with examples, once it is stable.
2. **Next — first skills by the blckwall team**, shipped with Lucy.
3. **Later — community skills.** Anyone will be able to write and submit a skill. This opens only after a security audit of the engine; every skill will be reviewed before it is published.

## Ideas welcome
Something you would like Lucy to notice? [Suggest a skill](../../../issues/new?template=skill-idea.yml).
