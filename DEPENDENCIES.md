# Dependencies and lifecycle

Items relate to each other in exactly three ways. Every relationship
is declared by the item that has it, checked by `node scripts/check.ts`, and
enforced by Vakyartha. There are no exceptions for built-in items.

## Relationships

**Part of Vakyartha.** Core skills that describe and operate Vakyartha itself
(building and running apps, surfaces, health checks, decisions, workspaces)
ship inside the Vakyartha product and change only with a Vakyartha release. They
are not catalog items. They can be turned off but never uninstalled; they leave
only when Vakyartha is uninstalled. Skills Vakyartha requires to work (for
example surface design) cannot be turned off either.

**Part of an app.** A skill that only works with one app ships inside that app
(`exports.skills` in `app.json`, files under the app's folder). It is never a
separate catalog item. Its lifecycle is the app's lifecycle.

**Requires.** An item needs another independent item to work: a skill needs
another skill or an integration, an app needs an integration (derived exactly
from its `entitlements.mcpTools`, `<integration>__<tool>`) or another app's feed
(`app-<id>__<tool>`). Skills declare theirs in `metadata.requires`, for example
`"skill:presentation integration:weather"`. A target is an item in this catalog
or a built-in that Vakyartha declares.

**Enhances** (optional). Used when present; never blocks anything. Skills declare
it in `metadata.enhances`. For an app it is derived: an owner whose every declared
tool is marked `"optional": true` in `entitlements.toolPurposes` enhances the app
instead of being required by it.

## Capabilities

A capability is a job a tool does (`web.search`, `weather.forecast`). The
vocabulary is the `vocabulary` list in `capabilities.json`, each id with one
plain sentence; it grows only by review, and the signed index carries it. A job
whose results are pages found or read (`web.search`, `web.read`, `web.crawl`,
`research.report`) says `"returns": "documents"`: Vakyartha takes the figures
their text states, by reference, and never copies their records as data. Such a
job also says how it reaches sources: `"sources": "find"` finds them with no
address given (`web.search`, `research.report`), `"sources": "read"` reads one at
a given address (`web.read`). Vakyartha reads again with them when an answer
chose only search results it never opened, or names what is missing while a job
that finds sources is unused.

- Every tool says what it does: an integration maps each tool its server lists in
  `tools.capabilities` (`{ "<tool>": ["id", ...] }`), and every exported app tool
  lists `capabilities`. An integration whose calls spend the person's paid quota
  or credits sets `"metered": true`.
- **Coverage** (optional): one sentence on an integration or app, `"coverage"`, when what its jobs cover is less
  than the jobs' own sentences say, such as one country's exchange or one central bank's publications. It is a fact
  about the item for a host to use; a host decides where to show it.
- A skill step asks for a job with `- capability: <ids>` when any provider of that
  job serves it (a web search, documentation). Vakyartha offers the step every
  ready provider, the tools it names first. A step that needs one exact tool, such
  as an app reading its own data or a call with provider-specific arguments, names
  that tool only.
- `requires` and `enhances` may name `capability:<id>`: met by any ready tool that
  does the job, so no one provider is required.

Ids are identifiers, never words matched against a request.

## What Vakyartha does

| Action | Part of Vakyartha | Part of an app | Requires |
|---|---|---|---|
| Add | Installed with Vakyartha | Comes with the app, in the same review | Missing requirements are listed and offered, each as its own draft |
| Turn on | On by default | Available once the app is published | Refused until every requirement is installed and on; shows "Needs X" |
| Turn off | Allowed, except skills Vakyartha requires | Allowed | Allowed |
| Uninstall | Never; only by uninstalling Vakyartha | Refused while the app is installed: turn it off, or remove the app | Allowed; when other items need it, a confirmation names them |
| Update | Only with a Vakyartha release | Updates with the app, in the same review | The review shows requirements added or removed |
| Removal of the owner | Uninstalling Vakyartha removes them | Removing the app removes its skills | Items that need it pause with "Needs X"; they are never deleted |
| A requirement is turned off or removed | Not applicable | Not applicable | Dependents pause automatically and resume when it returns |

## Rules the check enforces

1. Every `requires` and `enhances` target exists in this catalog or is part of Vakyartha, as declared by the Vakyartha release the catalog supports.
2. A skill that requires an app is not allowed as a separate item: it belongs inside that app.
3. Skill names are unique across standalone skills and skills shipped inside apps.
4. Requirements form no cycle.
5. A release item never requires or enhances a development-only item.
6. `provides` in `capabilities.json` counts release items only.
7. Every capability id used (integration tools, app exports, skill steps, `requires`, `enhances`) is in the vocabulary, listed once with an about sentence.
8. Every exported app tool declares at least one capability; every tool an integration offers through `tools.only` is mapped; `metered` is true or false; `coverage`, when given, is one sentence of 10 to 200 characters on one line, ending as a sentence ends in its script. Nothing requires coverage of any job.

## Development-only items

An app (`"channel": "dev"` in `app.json`) or a skill (`channel: dev` under `metadata`) may be marked for development builds only. It lives on `main` with every other item, passes every rule above and is public like the rest of this repository, so it carries nothing that must stay private.

- A signed release leaves it out: it is not in `index.json`, has no archive, is not on the website and needs no version from `version.ts`.
- Vakyartha's development build (Vakyartha Dev) bundles it together with the release items; Vakyartha's release builds never do. To release it, remove the channel (or set it to `release`), give it a version, and release the catalog as usual.
- Integrations follow Vakyartha's release and have no development channel.

## Signed releases

Every catalog release is signed. The signed object is the exact bytes of
`index.json`, which lists every archive with its SHA-256; the signature
(`index.json.sig`, Ed25519, lowercase hex) therefore covers every item in the release.

- The private key is held only by the owner, in the macOS Keychain on the
  owner's computer. `node scripts/sign.ts` signs a built release after the owner
  confirms the version at the terminal. CI never holds the key; it verifies the
  signature and refuses to publish an unsigned or mis-signed release.
- The public key is `keys/catalog.pub` in this repository. Vakyartha compiles in
  the key from the release it pins and accepts nothing that does not verify.
- Vakyartha's release builds bundle the release items of the release they pin and
  verify them against the same signature when they are built.

## Changing what Vakyartha ships

People may change any shipped item: core skills, app skills, apps and
integrations. Vakyartha keeps the exact signed original beside the change.

| Situation | What Vakyartha does |
|---|---|
| An item is changed in Vakyartha | It is marked **Changed by you**, is never shown as verified and is never re-signed |
| Reset | **Reset to Vakyartha version** restores the exact signed bytes of the installed release and verifies them again |
| A new signed version arrives for a changed item | The review shows the change beside the new version; the person keeps theirs or resets and updates. Nothing is overwritten silently |
| Files change on disk outside Vakyartha | The item fails its integrity check, is marked, and reset is offered |

## Integrations follow Vakyartha's release

An integration reaches the network, so the hosts it may reach and the key each
host receives are compiled into Vakyartha from the release it pins. Vakyartha
offers the integrations compiled into it. A newer catalog release may list an
integration this Vakyartha does not have; it is shown as needing a Vakyartha
update and cannot be added until then.
