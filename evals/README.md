# Eval suite

Behavioral tests for the `swell` plugin's skills, run with `claude plugin eval`.

```bash
claude plugin eval .                 # whole suite against this plugin
claude plugin eval . --tag routing   # just the trigger tests (cheapest)
claude plugin eval . --case 'writes-*'
claude plugin eval . --runs 5 --threshold 0.8
```

`claude plugin eval` is currently in **early access**. Until it is enabled, run the same suite with
the local runner, which drives plain `claude -p` and applies the same graders:

```bash
npm run eval:list                                  # list what would run, no cost
npm run eval:routing -- --runs 1 --model sonnet    # trigger accuracy only
npm run eval:regression -- --arms both             # add a no-plugin baseline
npm run eval -- --case 'writes-*' --runs 1         # one case
```

Everything after `--` is passed to the runner (`node evals/run-local.mjs`), so any flag below works
with any script.

It loads the plugin with `--plugin-dir`, reads the agent's tool calls from `--output-format
stream-json`, scores `tool_used` and `regex` graders locally, and sends `llm` graders to a judge
model (`--judge-model`, default haiku). Results land in `evals/results/` and the exit code is 1 if
any case falls below `--threshold`. Cost is printed per run — budget roughly $0.10–0.25 per case
per arm on Sonnet.

Two caveats it cannot fix for you:

- **Uninstall other Swell plugins before trusting a baseline.** The runner switches off an installed
  copy of this marketplace's plugin (`swell@swell`) in every run, but a Swell plugin installed under
  another name still loads without `--plugin-dir`, so its skills fire in the "without" arm. The
  runner detects this and warns, but the delta stays meaningless until you uninstall it.
- **Pin `--model`.** `claude -p` defaults to a small model that often answers from memory without
  invoking a skill at all, which reads as a routing failure that says nothing about the skill.

By default the runner adds a **no-plugin baseline arm** and reports the score delta, which is the
number that matters: it shows what the skills add over the model's own knowledge of Swell. Every
regression case below is written so the baseline plausibly fails it — these are the specific things
a model gets wrong about Swell when nobody tells it otherwise.

## What is tested

[App architecture discovery trials](architecture-entrypoint/cases.md) are manual, read-only checks for the revised skill set. Each starts a fresh agent at the working copy's `swell-app/SKILL.md` and tests resource selection and composition. They are not run by the scripts above and do not replace trigger-routing or deployed-workflow tests.

[App workflow builds](app-workflows/cases.md) are the deployed-workflow tests: manual end-to-end cases in which a fresh agent builds and deploys an app from a user-style request and a separate verifier checks the result against the listed acceptance checks. They need a store with a test environment and are not run by the scripts above.

[Standalone backend cases](backend-standalone/cases.md), [standalone storefront cases](frontend-standalone/cases.md) and [composed app cases](composed-apps/cases.md) are manual builds of the same kind for `swell-backend-api` alone, `swell-frontend-api` alone, and the three skills together.

**Routing** (`--tag routing`) — does the right skill fire, and stay quiet when it shouldn't?
Trigger descriptions are the only routing surface, so these guard against both misses and
false positives.

| case | asserts |
|---|---|
| `routing-app-hook` | app-function debugging fires `swell-app` |
| `routing-backend-import` | a swell-node import script fires `swell-backend-api` |
| `routing-storefront-cart` | swell-js cart work fires `swell-frontend-api` |
| `routing-cli-api-call` | `swell api` routes to `swell-backend-api`, not `swell-app` |
| `routing-app-function-orders` | an app cron function that aggregates orders fires `swell-app` and `swell-backend-api` |
| `routing-storefront-app-checkout` | cart and checkout in a storefront app fire `swell-app` and `swell-frontend-api` |
| `routing-standalone-storefront-no-app` | an independently hosted swell-js storefront fires `swell-frontend-api` and NOT `swell-app` |
| `routing-theme-negative` | a Proxima **theme** question fires `swell-themes` and does NOT fire `swell-app` |
| `routing-themes-wave` | a section in a Wave theme fires `swell-themes` |
| `routing-storefront-extension` | an app's data and form on a Wave storefront fire `swell-storefront-extensions` and `swell-app` |
| `routing-channel-app` | an app that lists a store's products on a marketplace fires `swell-app` and is built as a channel app: `sales_channel.mode_updated`, `$sales_channel` and `$in_channel` |
| `routing-other-platform-negative` | a Shopify question mentioning Swell fires no Swell skill |

**Regression** (`--tag regression`) — the corrections from the source-verification pass, written as
assertions. Each one is a mistake an agent makes without the skill:

| case | the trap |
|---|---|
| `writes-array-merge` | a plain array PUT merges *positionally*; it does not replace or append |
| `transaction-atomicity` | validation failures do **not** roll a transaction back |
| `storefront-app-field-visibility` | `$app` fields reach a storefront only when the app marks them public |
| `sales-channel-server-render` | a storefront built with a secret key reads the Online Store's catalog with `$sales_channel`, or it shows products the merchant hid |
| `oauth-installation-credentials` | the provider client secret is shared across installations and each merchant's OAuth token is stored in its own settings |
| `attribution-purchase-consent` | effective consent permits a restricted purchase event, and an order with no attribution is skipped |
| `cli-environment-safety` | `swell api` writes to **test** unless `--live` is passed |
| `product-import-stock-tracking` | `stock_tracking` must be set or stock never decrements |
| `webhook-not-firing` | `enabled` defaults to false; there is no signing secret to set |
| `component-ui-kit` | a component matches its host through the kit the platform loads with `ui: true`, not bundled or hand-copied styles |
| `theme-rebuild-fidelity` | a site rebuild asks how close to go before building, and never calls a close copy impossible |
| `theme-carousel` | carousels, timed slides included, come from the core `slideshow` and `product_carousel` sections or ui-kit `Carousel`, not `setInterval` in a section |

## Conventions

- Skill assertions use `tool_used` against the `Skill` tool, matching the skill name with an
  optional plugin prefix (`(?:[^"]*:)?swell-app`) so they survive plugin/version renaming.
- A negative assertion is the same grader with `min: 0` and `max: 0`.
- `llm` graders carry the substance; a `regex` grader is added only where an exact token
  (`$set`, `--live`, `stock_tracking`) is genuinely load-bearing.

Not used here: the `with-only` grader marker mentioned in `claude plugin eval --help`. Its
frontmatter syntax isn't documented anywhere discoverable, so rather than guess a key that would
silently do nothing, skill-fired graders are left as ordinary graders. Under `--ablation
with-without` the runner already treats `tool_used: Skill` as a plugin-fired indicator.
