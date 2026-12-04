# Working on radar-rag

A Java 25 / Spring Boot 4.2 / Spring AI 2.1 service over a Notion archive, plus a typed Python eval
harness in `evals/` that tests it as a black box over HTTP. `README.md` covers what it does;
`docs/stack-plan.md` holds the decisions and the milestones, each with a status line. This file covers
what will waste your time if you assume it.

What earns a place here: the command, what it covers, and the trap. Rationale belongs in the code
comment, the commit body or the stack plan.

## Commands and what they cover

- `scripts/fetch-models.sh` — the embedding model into `models/`, pinned and sha256-checked. The
  service does not start without it.
- `mvn -B verify` — unit tests plus the `*IT` integration tests on Testcontainers pgvector (needs
  Docker). Homebrew's `mvn` runs on whatever `JAVA_HOME` names; it must be a JDK 25.
- `cd evals && uv run ruff check && uv run ruff format --check && uv run mypy && uv run pytest` —
  exactly the CI `evals` job. `pytest -m service` needs a running service and is CI's.
- `docker compose --profile app up --build` — the shipped image beside Postgres, 2 GiB, no swap.
- Deploy (`deploy.yml`) runs only on `main`: Workload Identity trusts only this file on this
  repository's `refs/heads/main` (its `workflow_ref`), so neither a PR nor another workflow on `main`
  can deploy; renaming or moving `deploy.yml` breaks deploys until the provider condition changes.
  Weekly sync (`sync.yml`) posts `/sync` with `SYNC_SECRET` to `vars.RADAR_URL`.
- CI `eval-retrieval` builds and runs the image and gates on hit@5 flips against
  `evals/results/baseline.json`. A PR that touches only `*.md` and `docs/` skips `build`, `evals`
  and `eval-retrieval` by job `if`; they are required checks, so a workflow `paths` filter would
  leave them pending and the PR unmergeable. CI `eval-llm` is paid (~$4.4) and runs only on the owner's `eval:llm`
  label or dispatch: never trigger it without the owner's yes.

## Traps

- **Vectors must stay bit-identical.** The retrieval gate fails on one flipped hit. `OnnxEmbeddingModel`
  mirrors ATen's summation order and Spring AI's passage text (`getFormattedContent(NONE)`); change
  either and near-ties reorder. A deliberate model change re-baselines from the CI artifact, never from
  a dev machine.
- **Memory tests need swap off.** Docker's `--memory` lends as much swap again; use `--memory-swap`
  equal to `--memory`, as CI and compose do. Cloud Run has no swap.
- **The AOT cache is flag-sensitive.** The training run in the Dockerfile must use the entrypoint's
  `JAVA_FLAGS`; a different `--enable-native-access` drops the cache silently, and cached adapters or
  stubs from another CPU crash with SIGILL, which is why both are off.
- **Dependabot (docker) offers the build image on a newer JDK.** The `maven` tag carries the JDK, and
  `pom.xml`, CI's `setup-java` and the runtime image are on 25; on another, `mvn verify` tests one
  javac's classes and the image ships another's. Decline it and move the tag's Maven part by hand.
- **Spring AI spans carry content.** The vector-store span records the query text and
  `ChatContentObservationFilter` puts the prompt and answer on the chat span; `PRIVACY.md` says so and
  must change with them. So `deploy.yml` sets no Langfuse keys: adding them back traces every visitor's
  question, against `PRIVACY.md` and github-radar-ui's `/ask` footer.
- **Workflow logs are public.** Connection details live in Secret Manager (`postgres-url` and the
  rest), never in a workflow or a repository variable, whose expanded values appear in the log.
- **Scheduled workflows stop after 60 days without repository activity** (GitHub, public repos).
  Re-enable Weekly sync in the Actions tab if the demo's data stops moving.
- **golden_v1 queries `source: trending` only.** Its labels are trending rows; the stub also serves
  blog, and an unfiltered golden_v1 run counts every blog row as a miss. `/ask` searches every source,
  balanced in turns, so a second golden_v1 step runs over every source with its own baseline
  (`baseline_v1_all.json`); it and golden_v2 measure `/ask`'s retrieval. The trending-only run's
  fixture stamp then covers `trending.json` alone, which is why the baseline survived blog's arrival.
  Re-freezing `trending.json` moves that baseline; re-freezing `blog.json` does not.
- **Retrieval without a source reads the question.** A category counts only beside 類 / category,
  and only when the question names one and does not exclude it (`QueryHints`): golden_v1 says "agent"
  or "tools" in 22 topic questions, and a looser rule filters their answers away. Recency is a ranking bonus, so the trending-only golden_v1 run, which passes a
  source, never sees either. golden_v3 measures both by precision and nDCG; every item hits at 5.
  A question naming 套件 / package / repo / library takes trending first; 工具 / tools does not, for the
  same 22 questions. 35 of golden_v1's 62 say 套件 or packages, so that word list moves golden_v1 over every source.
  A repo named as owner/name (`RepoNames`) comes first and takes trending first; no golden question names one,
  so only `SearchControllerTest` and `RepoNamesIT` guard that path.
- **The live `/ask` takes no harness traffic.** Under `prod` it needs a Turnstile token from github-radar-ui's page,
  so evals run against a local or CI service, which has no Turnstile secret and checks nothing.
- **Outside `prod` only a loopback `Host` gets an answer** (`LoopbackHostFilter`): reaching a dev run or
  the container by any other name (a LAN address, a compose service name) is `403`. CI and the harness
  call `localhost`.
- **Boot's `JsonMapper` reads at most 16 KiB** (`spring.jackson.factory.constraints.read`), which caps
  request bodies; a client built on it, rather than on `RestClient.builder()` as `NotionClient` and
  `TurnstileVerifier` are, would fail on a Notion page of rows.
- **Deploy, the LLM eval and CI's `dependency-graph` job trust no Actions cache** beyond the
  sha256-checked model: any job on `main` can write it, and each holds a credential (the deploy
  identity, the Anthropic key, a `contents: write` token). Adding `cache-from`, `cache: maven`, uv's
  cache or `~/.djl.ai` back to any of them reopens that.
- **Dependabot sees the resolved Maven tree only through `dependency-graph`**, which submits it on each
  push to `main`; without it GitHub reads `pom.xml`'s direct dependencies alone, and a CVE in a
  BOM-managed library (Tomcat, Jackson) raises no alert.
- **Merges wait on CodeQL.** The `main` ruleset requires CodeQL code scanning results (security alerts
  high or higher, alerts at error) beside the three CI checks. An analysis still running, or CodeQL
  default setup turned off in the repository settings, blocks every PR, docs-only ones included; the
  blocked merge does not say which.
- **The `prod` profile is invisible to the gates.** Only the deployment activates it: low effort, rate
  limits, a required `SYNC_SECRET`. Turning it on in CI throttles the harness's 62 queries from one
  address and moves the LLM gate off the effort it was measured at.
- **The required checks never call the judge.** A bump of the judge's path in `evals/uv.lock`
  (deepeval, anthropic) goes green without the LLM gate having run. Ask the owner for `eval:llm`
  before merging one, and read the per-item scores (`docs/results.md`, "Limits of these numbers").
- **Document ids are Notion page ids, and the page links on them.** A source links to github-radar-ui's
  `/trending/<page id>` or `/blog/<page id>`; re-keying documents breaks those links. github-radar-ui
  keeps both routes and messages this repo before changing them.
- **`/ask` is a cross-repo contract.** github-radar-ui's `/ask` page calls `POST /ask` from the browser
  (CORS for its origin only; `prod` also refuses a Turnstile token issued on any other host, so a new
  site host means changing both: `radar.ui.host` here, `PRODUCTION_HOST` there). The request (`{q}`
  plus `X-Turnstile-Token`), the response shape (`answer`, `citations`, `sources`, `usage`; each row's
  `id` a Notion page id) and the statuses it
  maps (403 bot check, 429 rate limit, 502/503 model) are its contract: change them only after
  messaging the github-radar-ui session. So is the stream an `Accept` naming `text/event-stream`
  selects: events `sources`, `delta`, then one `done` or `error`, and `done` is the only success
  signal (a refusal ends in `error`). The JSON mapping must keep no `produces` condition: that is what
  keeps `*/*` (the harness, httpx's default) on JSON. The contract's test is the recording in
  `src/test/resources/contract/` (`AskFlowIT` compares every `/ask` body to it; `-Dcontract.write`
  re-records), which github-radar-ui copies verbatim into `lib/__fixtures__/contract/` and feeds to
  its parser: a contract change is a red `AskFlowIT`, a new recording, and a PR there carrying it.
- **`/ask`'s system prompt names the archive's scope.** The trending rows are whatever ai-assistant's
  `github-trending` skill's Scope admits (AI/agent plus four capped adjacent fields); when that
  Scope changes, the prompt changes with it, or the model misdescribes the rows it is handed.
- **The LLM judge sees only what `llm.as_handed` gives it.** That is each row as `/ask` hands it to
  the model: `AskController.citationDocument`'s title, category and chart run, then the text, rebuilt
  from `/search` metadata. A fact given to the model anywhere else (a new line of context, the system
  prompt) is unsupported to the judge: on row text alone it deducted for a correct chart run, week or
  category in 24 of 42 answerable items (CI run 47402846308).
- **Langfuse orgs created on or after 2026-09-16 have no legacy read API.** Read traces through
  `GET /api/public/v2/observations` with explicit `fields`.
- **Docs move with the code.** A milestone's status line in `docs/stack-plan.md`, the README,
  `docs/api.md` when an endpoint, status or the `prod` profile changes, `docs/results.md` (and the
  README's table) when a gate's numbers move, `evals/README.md` when a harness command changes, and
  `SECURITY.md` / `PRIVACY.md` when exposure or data flow changes, `docs/external-services.md` when a
  service is added or dropped.
