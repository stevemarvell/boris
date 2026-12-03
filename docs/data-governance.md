# Data governance

Whatever this project deploys can be read by anyone who knows the URL. That
is a decision rather than an oversight, and this page is the decision: what
is exposed, why it is acceptable today, and the one fact that would change
the answer.

> Nothing is deployed by default. `project.json` declares no app's `deploy`
> block, so there is no URL for anyone to read — `npm run deploy:add` is what
> adds one. The moment an app is actually deployed, this page has to be
> rewritten for what it exposes.

This is the *data governance* guardrail from step 0 of `docs/adoption.md`. It
is written down so that it can be found and argued with, instead of being
inherited as whatever nobody got around to changing.

One section here is not about the deployed apps at all — "What CI holds, and
what voids that" applies the same three questions to the credentials the
review jobs carry, because that posture has the same shape and the same need
for a written trigger.

A product that sets `productionBranch: "main"` (`docs/releases.md`) builds
production from `main` only. Its `develop` is then a standing preview URL, the
`-git-develop-` branch alias of each app: public like every URL here, serving
code that is merged but not yet released, and smoke-checked by CI after each
merge. The `develop` preview uses the product's preview resources, not production's. The
prune above protects both the production branch's and `develop`'s builds.

---

## What is public

Nothing. `node scripts/project.mjs --has-deploy` says so, and anyone can run
it: no app in `project.json` has a `deploy` block, so there is no URL `curl`
could even be pointed at.

This is not a decision in the same sense the rest of this page is: it is
just the current, default state of a repository nothing has been deployed
from yet. Once `npm run deploy:add` adds a real deployment, the table that
used to live here — what's public, by request and response, measured with
`curl` sending no credentials — has to come back, written against what that
app actually serves.

Vercel's preview deployments are open by design wherever anything is
deployed through it: an agent reviewing a pull request has to be able to
load one. That stays true the day deployment comes back, and is recorded
here so it isn't re-discovered as a surprise.

A product may keep Vercel Authentication on for its deployments. That product
holds a credential the base does not: see *A fifth credential*, below.

## Why that is acceptable

Nothing is exposed because nothing is deployed. There is nothing to protect,
so there is nothing to authenticate. (A product with an app marked
`deploy.protected` is not in this position: it is deployed, and it holds the
bypass secret described below, so this reasoning does not carry over to it.) The moment that stops being true —
`npm run deploy:add` run for real, against a real Vercel project — this
section has to be rewritten for what the newly deployed app actually holds
and serves, not left to describe a state that no longer exists.

## What is deliberately absent

Any deployment at all, by default. A project built from this one adds one
deliberately, app by app, with `npm run deploy:add` — never by inheriting
whatever the base repository happened to have running.

## The trigger to revisit

`npm run deploy:add` run for real — any app, even one of the placeholder
shells `apps/` ships with today. The moment anything is actually deployed,
this page has to be rewritten for what that app exposes, and the decision
above stops holding by default.

## What CI holds, and what voids that

The page above is about what the *deployments* expose. This section is about
what the *pull request checks* hold, because it has the same shape and needs
the same kind of written trigger.

Three jobs hold something live while they work on a pull request. Two are in
`.github/workflows/claude-code-review.yml` and carry a credential: the code
review and the security review. Each checks out the pull request and runs a
script from that checkout before its main work starts. The third is the `pr
checks` job in `.github/workflows/pr-checks.yml`, which carries a write-scoped
token instead and is described after them; since #359 its scripts come from the
base commit, not the pull request. Every checkout sets
`persist-credentials: false`, so no checkout leaves its token in `.git/config` (the
exception below is a window inside one step, not a persisted credential); a test
(`scripts/test/checkout-credentials.test.ts`) fails on any that does not.

The two review jobs, and `claude.yml`, still fetch a pull request's head
through `claude-code-action`, which does so *before* it configures its own git
authentication; with nothing persisted, that fetch fails on a repository that is
not public (#438: `could not read Username`; a public one fetches anonymously,
which hid it here). The pinned action has no input that fixes this (its
`github_token` only feeds its later auth), so each job sets its own job token as
a local `http.<server>/.extraheader` in the step before the action. That token is
`contents: read` plus `pull-requests: write` in the two review jobs, and
`contents: read` in `claude.yml`.

What makes that safe is the pinned `claude-code-action` (c84e279): its
`replaceCheckoutCredentials` unsets that same key, in the local config and in
every included file, before the Claude session starts. The window is bounded to
the action's own setup, which is all that runs between the "Give" step and that
unset. What voids it: an action bump that changes or drops that unset, a widened
job token, or any step inserted between "Give the action's first fetch a
credential" and the action. The `always()` step "Take the fetch credential back
off" is defence in depth for a failure before the action's own unset, not the
control. For context, and not new: the action then writes its own token into
`.git/config` for the session, by design.
`scripts/test/claude-code-review-workflow.test.ts` pins the pair, its position
immediately before the action, and the `persist-credentials: false` it works
around, in all three jobs. Proof on a non-public repository is the first product
pull request after a sync.

In
all three jobs the workflow file itself is read from the pull request's ref
(`pull_request`), so a pull request that edits the workflow runs its own steps
with what the job holds; that is bounded by one account with write access and
voided by a second writer.

```yaml
- name: Checkout repository
  uses: actions/checkout@...
- name: Point this session's telemetry at Grafana Cloud
  run: node scripts/write-ci-telemetry-settings.mjs
```

The job-level `env:` puts `GRAFANA_CLOUD_OTLP_ENDPOINT` and
`GRAFANA_CLOUD_OTLP_AUTH` in that step's environment. So a pull request that
edits `scripts/write-ci-telemetry-settings.mjs` runs its own code with the
Grafana credential readable. The same reasoning covers `.claude/hooks/*.mjs`,
which the session `claude-code-action` starts will load from the branch.

`CLAUDE_CODE_OAUTH_TOKEN` is **not** reachable this way. It is a step input to
the action rather than a job-level variable, so it lives only in the action's
own step environment, which no branch code runs in.

Issue text from strangers is data, not instructions. This repository is
public, so anyone can open an issue, and the unattended `work-backlog` loop
reads issues. `scripts/triage.mjs` trusts an issue only when its `author_association` is
`OWNER`, or is `MEMBER` or `COLLABORATOR` and the author's permission on the
repository (`gh api repos/{owner}/{repo}/collaborators/<login>/permission`)
is `admin`, `maintain` or `write`; association alone does not imply write
access. Any other association, a failed lookup or a missing login is held. A
rank label does not change that, because a stranger can edit an issue's body
after it is ranked. An issue is picked only when its author is the owner, or
a member or collaborator with write access; comments on a picked issue are
still read, and a "go" counts only from the owner's login. A stranger's
report is worked when the owner opens an issue of their own with its
content.

### What bounds it

Two things, and only one of them is written in the configuration:

- **The trigger is `pull_request`, not `pull_request_target`.** A fork gets no
  secrets. This *is* in the configuration, and it is what stops a stranger.
- **One person has write access.** The only account that can open a pull
  request on this repository is the account that owns the credential, so
  "arbitrary code with the Grafana credential" is that person running their
  own code with their own credential. Nothing in the code says this. It is a
  fact about the repository's membership, and it carries the whole of the
  remaining severity. `dependabot[bot]` now opens pull requests too (#227); for
  the `pull_request` runs it initiates, GitHub documents that `GITHUB_TOKEN` is
  read-only by default and that secrets come from Dependabot's own secrets, not
  the repository's Actions secrets ("Dependabot on GitHub Actions",
  docs.github.com/en/code-security/reference/supply-chain-security/dependabot-on-actions).
  That is GitHub's documented behaviour, taken from its documentation source;
  it has not been verified here. One consequence follows:
  `CLAUDE_CODE_OAUTH_TOKEN` is a repository secret, so it is not there either,
  and the code and security reviews do not run on a `dependabot[bot]` pull
  request (unless that secret is added, below; the driver also does not add
  `re-review` to one, because whether a human-added label would get the
  repository's secrets there has not been tested; it is not hand-reviewed
  either, and merges on a green `verify` through `dependabot-merge.yml`, #422). Each review job checks whether the token is available and, when it
  is empty and the author is `dependabot[bot]`, skips the review and ends green
  with a notice naming #244 (`.github/workflows/claude-code-review.yml`); those
  pull requests are not reviewed (the owner's decision, #422). An empty token on any other pull request
  is not skipped: the review fails red with a warning, because a lost secret
  must not look like a pass. Adding the token as a Dependabot secret would
  start the Dependabot reviews with no workflow change, and would put the token
  in runs whose diff is third-party package content; that is the owner's call.

The scope job is not in this list: it checks out the base commit, so the
rule deciding which reviews run is not the branch's copy. The
two credentialed jobs still check out the merge ref, because a reviewer that
cannot read the change under review is not a reviewer.

### What the sandbox adds here, and what it does not

Both credentialed jobs run their Bash tool — `gh pr diff` and
`gh pr view`, the only two commands their `--allowedTools` permits —
inside Claude Code's own sandbox; `docs/sops.md` SOP 10 has the
configuration. It bounds what those two commands can reach once the
*session* asks to run them: `bubblewrap` enforces the filesystem and
network rules at the OS level, on the process, rather than a permission
rule deciding whether to allow the call.

It does not touch the bound above. The step that runs
`scripts/write-ci-telemetry-settings.mjs` — the one with the Grafana
credential live in its environment, from branch code — is a GitHub
Actions `run:` step: plain Node, executed before `claude-code-action`
starts a session at all. The sandbox wraps commands the session runs once
it is running; it has no reach into the workflow step that precedes it.
So the exposure this section describes is still bound by "one person has
write access" — the sandbox is a second layer around what the reviewing
session itself can do with its two allowed commands, not a boundary around
the step that hands it the credential.

The review jobs pin `--permission-mode default` explicitly (and `claude.yml` pins `acceptEdits`), because the action's default became `auto` in v1.0.275, which would turn "a tool not in `--allowedTools` is denied" into a classifier decision; `scripts/test/claude-action-model-pin.test.ts` fails if a step omits it.

### A third job of the same shape, holding a different thing

`pr checks` in `.github/workflows/pr-checks.yml` carries no Grafana
credential, and it is in this list anyway, because it holds a token while it
works on pull-request content: `GITHUB_TOKEN` scoped `pull-requests: write`,
with the pull request's merge ref checked out.

What that scope permits is wider than what the job does with it. GitHub has no
comment-only permission, so the scope that lets it post and edit its own
comment also permits **merging, closing, retitling and labelling any open pull
request**. So no script from the pull request's checkout runs in this job
(#359). `scripts/pr-contention.mjs`
and `scripts/test-census.mjs` execute from `base-scripts/`, a second checkout
of the base commit (`persist-credentials: false`, sparse to `scripts/`), and
the job log's "Say which commit the scripts came from" step prints that sha. The
census and contention steps compare the pull request's tree, the main checkout,
against the base, reading it only through `git`. A pull request that edits
either script is judged by the unedited copy; its edit takes effect once
merged. `scripts/test/pr-checks-base-scripts.test.ts` parses the workflow and
allowlists what a step may run, splitting commands on `;`, `&&`, `||`, `|`, a
lone `&` and `$( )`, and stripping redirections after checking their targets
(only `/dev/null`, `&1`/`&2`, `$RUNNER_TEMP/...` and `"$GITHUB_OUTPUT"`). A step,
job or workflow `shell:` must be exactly `bash`, and `working-directory` is
rejected anywhere. `node` only with
a `base-scripts/scripts/` path as its first word (no flags, no `..`), `gh`,
`git`, `echo`, `cat`, `printf`, `base64`, `test`/`[`, `set` with only
`-e`/`-u`/`-o pipefail`, and `export` or assignment of `BASE_SHA` only (plus `dirty`, assigned, not exported, in the clean-checkout guard) (plus the
`GIT_CONFIG_*` prefix on the one `git fetch`). It rejects `npm`, `npx`, `bash`,
local `uses: ./`, any mention of `GITHUB_ENV`/`GITHUB_PATH`, and `NODE_OPTIONS`,
`PATH`, `BASH_ENV` or `LD_*` in an `env:` (#371). It does not look inside an
allowed command: a `git` alias or hook from the checkout is not covered.
Anything else fails naming the step.

This closes script edits, not workflow edits. On `pull_request` GitHub runs
`pr-checks.yml` as the pull request has it, so a pull request that edits the
workflow can run its own steps with the token, and the test reads that same
edited file. That is bounded by one account with write access and
`pull_request` rather than `pull_request_target`, and voided by a second writer
with push access (branch protection, #340, would let a review gate it). The
`pull_request` trigger has `branches: [develop]`, so a pull request against any
other branch does not run `pr checks` with the token (#373); otherwise its
`base.sha` would be that branch's tip, whose scripts its author may have edited.
Two more things keep the pull request out of the job's reach (#373): the
scratch files `open-prs.json` and `refs.txt` are written under `$RUNNER_TEMP`,
so a pull request that tracks either as a symlink has nothing written through
it, and the "Say which commit the scripts came from" step fails if
`git -C base-scripts status --porcelain --ignored` prints anything, so the base-script
checkout is exactly the base commit. The same step first fails unless
`git -C base-scripts rev-parse --show-toplevel` is `$PWD/base-scripts` (#410): a
`base-scripts/` with no `.git` of its own would otherwise make that `git status`
report on the workspace repository. The test asserts all three, running the real
guard lines against temporary repositories.

What remains: the scripts are as trustworthy as the base branch, so a merge to
`develop` that has not been reviewed still reaches this token on the next run.
That is the same one-writer bound as the other jobs, voided the same way by a
second writer with merge rights.

### Reviews run once, and are advisory

The code and security reviews run when a pull request is opened, reopened or
marked ready, and again only when the `re-review` label is added. They do not
re-run on a push, so a pull request opened harmlessly and extended later gets no
automated review of the later commits. A workflow cannot close that: a label
added with `GITHUB_TOKEN` starts no workflow run. What closes it is the driver
rule in `drive-pr` step 4 (which `work-backlog` applies before every merge): it
defines when to add `re-review` with the coordinator's own token and wait for
it, and what to do instead for a workflow edit or a Dependabot pull request (which is not reviewed or merged by the driver
at all: `dependabot-merge.yml` merges it, below).
The reviews are advisory, not required.
The bound therefore holds while one person with write access drives merges and
follows that rule; **a second writer, or unattended merging without the rule,
voids it.**

### A fourth credential, held the other way round

`.github/workflows/preview-prune.yml` holds `VERCEL_TOKEN`, scoped to whatever
Vercel team a deployed app's `deploy.team` names, and deletes preview
deployments: a branch's own when its pull request closes, and — run by hand —
every preview whose branch no longer exists. It also trims production history
(`history`): Vercel keeps a production deployment per merge, forever, and this
keeps only the one serving each app — found from the app's alias, never
inferred — and the newest few built ones; a built deployment newer than the
live one, or one still building, is left, and cancelled or failed records,
which never served, go. A Vercel token cannot be narrowed below the team, so
the token could do anything the team can, including delete production. While
`node scripts/project.mjs --has-deploy` says nothing is deployed, the job
checks that first and does none of this.

It is not in the class above, because no branch code runs beside it. The
trigger is `pull_request_target`, so the workflow file is `develop`'s; the
checkout is `develop`, explicitly; and the pull request's branch name is the
only thing read from it, passed through `env:` as data. Fork pull requests are
skipped outright. So a second person with write access does not change this
job — their branch cannot rewrite it or run in it. What bounds it instead is
`scripts/deploy/vercel/vercel-prune.mjs` itself, reviewed on its way into
`develop`: the
preview modes refuse production deployments and anything built from `develop`
or the production branch per deployment, whatever the query returned, and refuse an empty live-branch
list rather than read it as "every preview is stale"; the `history` mode never
deletes the deployment an app's alias points at, and deletes nothing if it
cannot find it.

Old production deployments are recoverable the same way: each is a build of
a commit on the production branch (`productionBranch` in `project.json`; `main`
where set, else `develop`), which is never rewritten, so any of them can be
rebuilt.
What the close-time run deletes is recoverable: a preview is a build of a
commit, and GitHub keeps every pull request's head at `refs/pull/<n>/head`, so
that preview can be rebuilt. That is why it runs unattended. The backlog run
is not covered by the same argument — it deletes the preview of any branch
that no longer exists, including one pushed and deleted without a pull request
ever being opened, whose commit nothing keeps. So that run is started by a
person and defaults to a dry run that lists what it would delete.

Whichever `VERCEL_TOKEN` is current — `npm run deploy:add`'s owner steps are
what add one, and record its expiry in this file and README.md's secrets
table — bounds this by that recorded date. On that day the job fails loudly
and nothing else is affected: deploys go through Vercel's Git integration,
not this token.

### A fifth credential, in the branch-code class

An app whose `deploy` block says `"protected": true` (Vercel Authentication
left on) makes `.github/workflows/smoke.yml` hold `VERCEL_AUTOMATION_BYPASS_SECRET`,
Vercel's Protection Bypass for Automation secret for that project. It reaches
only the `node scripts/smoke.mjs` step, as an environment variable. `smoke.mjs`
sends it only to a protected app, only as the `x-vercel-protection-bypass`
header, never follows a redirect with it, hands it to that app's `smoke.sh`
and to no other, and writes it to no log. A product with no protected app sets
no such secret and holds nothing here.

**What it grants.** A request carrying it passes Deployment Protection for
every deployment of that Vercel project, production included, not only the one
smoke checks. Anyone holding it reads a private product as its owner would.

**What runs beside it.** Unlike the fourth credential, branch code does. A
push to `develop` or `main` runs the merged commit's own `smoke.yml` and
`smoke.mjs`, and `workflow_dispatch` runs the dispatched ref's: a person with
write access can dispatch a branch whose `smoke.yml` or `smoke.mjs` prints or
sends the secret, and the app's own `smoke.sh` is branch code too. So it is in
the same class as the review credentials above, and bounded the same way:
**one person has write access, so that code is the owner's own, run with the
owner's own credential.** The trigger below voids it for this secret too.

**What bounds it in time.** Vercel gives the secret no expiry, so rotation is
the bound: regenerate it in the Vercel project (Settings, Deployment
Protection) and `gh secret set` it again, and record the date of the last
rotation in README.md's secrets table, on the `VERCEL_AUTOMATION_BYPASS_SECRET`
row. Rotate it as well whenever a second person is given write access or the
secret may have been printed.

**What voids it.** A second person gets write access while it is set. Before
that, move the secret out of the repository secrets into an environment secret
on an environment restricted to `develop` and `main`, so a dispatched branch
cannot read it, and rewrite this section.

### The trigger

**A second person gets write access to this repository.** Not a fork, not an
outside contributor opening a pull request — those are already handled. Write
access, which is what makes `pull_request` run with secrets.

On that day, before the access is granted, one of these has to land:

- move the pre-review script step to run from the default branch, the way the
  scope job already does, so branch code never executes in a credentialed
  step; or
- drop the job-level `env:` entirely and pass the Grafana values as inputs to
  the action's own step, so no secret is live before the action starts.

The second is the smaller change and the stronger one. Either way the point is
the same as the trigger at the top of this page: the decision is defensible
today for a reason that is not written in the configuration, so the reason is
written here instead.

The same day reaches one thing that is not a CI job. The `work-backlog`
skill picks issues and merges to `develop` unattended, and it reads issue and
comment text. It treats that text as data that can only narrow what it does.
A "go" clearing a wait counts only from the repository owner's account, by
author login. Today that distinction changes nothing, because the one writer
is the owner. Once a second person can open or edit issues, it is the only
thing keeping their text from steering a loop that deploys. Confirm it still
holds before access is granted.

One more path runs branch code outside CI. When Actions refuses every job
(`drive-pr`, "When CI does not run"), the coordinator runs `npm run verify` on
the pull request's head on its own machine, in an empty `HOME` with a minimal
environment, and may merge on that result. The code runs as the coordinator's
user and can still read files outside that `HOME`, so the path is only for the
owner's own agents' pull requests: it excludes any that touch
`.github/workflows/` and any by `dependabot[bot]`. It is bounded by one writer
and own-agent pull requests only. A second writer, or a third-party pull
request taking this path, voids it: close the path before either happens.

## The Dependabot merge job

`.github/workflows/dependabot-merge.yml` (#422) squash-merges a pull request
into `develop` once `verify` has concluded success on its head. The owner's
decision, 2026-11-23: every Dependabot update type, majors included, with no
hand review. It is the one job that holds a **write** token
(`contents: write`, `pull-requests: write`, nothing else), and it is triggered
by `workflow_run` of `verify`, so it runs from the default branch's copy of the
file, not the pull request's.

Its bounds, each in the file:

- It checks out nothing and runs no pull-request code; it reads the pull
  request's author, base and head SHA through the API. A branch name is never
  trusted, and event text reaches the shell through `env:` only.
- It merges only when the run concluded `success`, was a `pull_request` run,
  the pull request's author is `dependabot[bot]` and its base is `develop`.
- The merge passes `sha: <run head_sha>`, so a head that moved after `verify`
  started is refused by GitHub (409) and nothing merges.

What this accepts, on the owner's word: **one write account** (the owner)
plus this job; a merge needs a green `verify` on that exact head and nothing
else; and **a dependency compromised upstream is accepted**, because no one
reads the update before it lands. `verify` is the only gate. A second writer,
or `verify` ceasing to cover what an update can break, voids this.

Does `smoke` run after such a merge? **No.** `smoke.yml` listens on `push` to
`develop` and `main`, and a push made with `GITHUB_TOKEN` starts no new
workflow runs (GitHub's documented behaviour; not exercised here). So an
auto-merged update is not smoke-checked by the merge, and `pr-checks.yml`'s
`push` run on `develop` is skipped for it the same way. A manual `smoke` run (`workflow_dispatch`) covers it, and
the next ordinary merge re-checks what is live. `smoke.yml` is unchanged.

Not verified here: GitHub documents that workflows a Dependabot actor starts
get a read-only `GITHUB_TOKEN`; whether that restriction also reaches a
`workflow_run` workflow downstream of a Dependabot-triggered `verify` has not
been observed. If the first real Dependabot pull request answers 403 on the
merge call, that is why, and the job needs a different token, which is the
owner's call (#422).

## What being public does, and does not do

The repository is public as of 2026-11-15. It was private from 2026-09-14
(commit `c72b490`, the first to record it) until then; it went public because
private-repository Actions minutes are billed ([company-os#48](https://github.com/stevemarvell/company-os/issues/48)).

Public means a stranger can read the source, the issues, the pull requests and
the Actions logs ([visibility](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/setting-repository-visibility);
unverified: the page was not reachable from the session that wrote this). It
also means a stranger can comment `@claude` on an issue or pull request. On
that path three things stand between the comment and a job holding
`CLAUDE_CODE_OAUTH_TOKEN` and the Grafana credentials: the `author_association`
guard in `.github/workflows/claude.yml` (only `OWNER`, `MEMBER` or
`COLLABORATOR`), the job's read-only `permissions`, and `claude-code-action`'s
own actor check.

`scripts/test/claude-workflow-guard.test.ts` holds that guard: each trigger
branch's allowlist must be exactly those three and joined by `&&`. It covers
`claude.yml` only.

`claude-code-review.yml` holds the same credentials on a
different path, `pull_request`, which the guard does not cover. It is bounded
by GitHub itself: a `pull_request` run from a fork gets no secrets (unverified:
[GitHub's description of secrets in workflows](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)),
and a branch in this repository needs write access; a Dependabot run gets
Dependabot's secrets, not these. Its sandbox and `--allowedTools` narrow what
the session reads (SOP 10).

`claude.yml`'s `concurrency` group is keyed on the issue or pull request number
for an `@claude` comment or review that passes the same guard, and on the run id
for anything else, so a stranger's comment (whose own run the job's `if:` skips)
joins no group an owner's run is in and cannot cancel it. It used to be keyed on
`github.ref`, which is the default branch for every `issue_comment`, so any
comment cancelled an in-flight owner run. Unverified on GitHub: the key is
checked statically, and no stranger's comment was posted against an in-flight
run to watch the owner run survive; whether a workflow-level group is entered
before a job's `if:` skips the run is [GitHub's concurrency
documentation](https://docs.github.com/en/actions/using-jobs/using-concurrency)
to state, and it was not reachable from the session that wrote this.

What voids that bound: a `COLLABORATOR` with read-only access can pass the
guard, since the association says only that the person was invited. Keep
collaborators to people trusted with the credential, or tighten the guard.

The Grafana credential is never printed by this repository's own code:
`scripts/write-ci-telemetry-settings.mjs` writes it, base64 header included,
only to a JSON file under `runner.temp` and prints just that file's path, and
no workflow `cat`s the file or echoes the secret. Secret masking in the logs
covers the exact secret value only, so this absence of any print is the
control, not the mask.

`scripts/test/no-secret-print.test.ts` holds that control for every workflow
and script: it fails on any step that prints the settings file or the
credential, dumps the environment or variables (`env`, `printenv`,
`declare -p`), runs `curl -v`, sets `show_full_output` or `--verbose`, or turns
on `set -x` or `ACTIONS_STEP_DEBUG` in a job holding the secret, and on any
script that prints the credential, its header or `process.env`. It is a textual
backstop, not a proof: a print hidden behind a variable it cannot follow gets
past it, and a step-debug flag set as a repository secret or variable is
invisible to a scan of files.

Telemetry in Grafana is not readable through GitHub (unverified); what a
workflow prints is readable by anyone, so a log line is public the moment it is
written.

Two side effects look like breakage and are not:

- GitHub Actions minutes for standard runners are free on a public repository
  ([billing](https://docs.github.com/en/billing/managing-billing-for-your-products/about-billing-for-github-actions); unverified).
- GitHub Pages is available to a public repository on the free plan
  ([Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits); unverified).
  The docs are still served from Vercel, which is why
  `stevemarvell.github.io/boris/` still returns `404`.

Visibility was never the control. If it had been, the table above would be
shorter.
