# Abstract Algebra

An interactive learning site for students exploring groups, rings, fields, and representations.

Live site: [Abstract Algebra](https://algebra.jeromegroup.org)

## Status

Concept-based teaching application imported from ChatGPT Sites; build and tests are checked in CI.
The interface pairs mathematical chapters and progressive notes with visual laboratories.
See [source coverage](docs/source-coverage.md) for the complete 17-section group-to-character reading route.
Course documents are excluded; access-controlled notes links are retained.

Reading stays public. Sign in with ChatGPT to save competency progress, reading position and
the shared square preference across devices. Guest answers last only for the session. Account
feedback distinguishes unsaved work, acknowledged saves, conflicts and expired sign-in.
Home provides explicit preview/import of old browser records and a lossless backup export.
Signing in preserves the original browser bytes and imports nothing automatically.

The concept sidebar spans every learning mode. Collapse it on a wide screen; open its labelled
dialog on a smaller screen. All 227 lessons, across six subjects, remain browsable.

Choose **Work on this argument** from a lesson to reconstruct a proof in blocks, keep questions,
compare retained teaching and consult selected prerequisites or laboratories. Return to your
writing with its unit context intact. Writing and self-review award no competency credit;
the existing transfer check and unit capstone retain their assessment rules.

Argument writing has its own explicit Save, conflict recovery and backup controls. Guest writing
lasts only in the current page; export before reloading or signing in. Preview an argument backup,
select one sheet, then save its fresh copy explicitly. Argument backups and deletion are separate
from progress backups, reset and undo. Older teaching editions remain attached to their original
writing and are labelled when current teaching differs.

Arguments are limited to 128 saved sheets and 4 MiB per account, 32 blocks and 96 KiB per complete
sheet. A block allows 16 KiB of writing and a 2 KiB question. Imports allow 8 MiB. Rejected saves
retain writing for correction or export. Unknown delivery retries the same captured save; its
operation window is 24 hours, with at most 4096 retained acknowledgements. Nothing is silently evicted.

## Local development

Use Node.js 24 or newer, then:

```sh
npm ci
npx vite
```

Build and run the existing checks on macOS or Linux:

```sh
npm run format:check
npm run lint
npm run build
node --test tests/*.test.mjs
```

The ordinary build is portable. `npm run install:ci` supports macOS and retains
`scripts/install-ci.sh` on Linux. The portable installer holds an exclusive project
lock and bounds npm plus its lifecycle subprocesses to eight minutes, with a
15-second termination grace. Inspect the PID in a stale `.sites-runtime/install-portable.lock`
before removing it. `scripts/build-verified.sh` retains the managed Linux build workflow.

For account verification, use the owned built-Worker launch in the verification skill.
It migrates an empty isolated D1 database before starting and enables local synthetic identities.
Hosted ChatGPT login and gateway identity-header stripping need separate production proof.

Agent entry point (JSON results, failures exit 1):

```sh
npm run agent -- help
npm run agent -- help --command inspect
npm run agent -- list --query symmetry
npm run agent -- lesson mh2220-dihedral
npm run agent -- prerequisites representations-maschke
npm run agent -- map --write
npm run agent -- verify --layer all --evidence outputs/release-verification.json
npm run agent -- verify --layer browser --built --shard 1/4 --evidence outputs/browser-1.json
```

Use [.agents/skills/verify/SKILL.md](.agents/skills/verify/SKILL.md) for an owned Worker,
read-only doctor, five scoped journey groups and cleanup that retains evidence.
The generated `lib/algebra/feature-map.json` inventories every lesson, route, prerequisite,
laboratory and verification obligation. Regenerate it after source changes; CI rejects drift.
`inspect <lesson-id> --owner <marker>` observes an isolated browser with exact accessible-label
actions; compact `help` and `help --command NAME` describe contracts and effects. Install its browser once with
`npx playwright install chromium`. `ALGEBRA_TEST_ORIGIN` runs browser checks against a matching
built application or production; ordinary browser checks own a fresh local instance. Local external
targets require their live owner marker. Verification artifacts
are written under ignored `outputs/`. Passing automation and independent mathematics review
are separate release gates. `--shard i/n` accepts positive safe integers with `i <= n`,
only for `--layer browser`; a passing shard provides partial coverage. CI builds once,
then runs four browser shards against that uploaded production artifact. Its required
`checks` status passes only when engineering and every browser shard succeed.
See `docs/overhaul-plan.json` and `docs/research/`.

The retained `scripts/install-ci.sh` and `scripts/build-verified.sh` wrappers target the Linux Sites environment.
The commands above work directly on the MacBook Pro. See [learning and account behavior](docs/learning-and-account-behavior.md).

## Source and rights

Imported from the existing ChatGPT Sites source at `95215a69eeff93af7533f63d09459b2e6c3bb49c`. This GitHub repository was generated
from `Jerome-Group/public-template`; it contains a source snapshot, not the Sites development history.
Existing `.openai/hosting.json` identifies the original Site. GitHub pushes do not automatically
publish a new Sites version.

Owned source and documentation are MIT licensed. Dependencies and vendored assets retain their
own licences and notices. Course PDFs and other course files are excluded and ignored. References
to access-controlled notes remain; access is governed by the Owner's Drive sharing permissions.
Credentials, private notes, and student data must never be committed.

The import applies Prettier formatting and records pre-existing ESLint findings in
`eslint-suppressions.json`; see ADR-0003. New lint errors remain gated.
