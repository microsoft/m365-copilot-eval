# Microsoft 365 Copilot Evaluations

**Test your Copilot extensions. Measure quality. Improve with confidence.**

Evaluate Microsoft 365 Copilot agents and plugins (in V2 Preview). Run repeatable tests and review results in HTML, JSON, or CSV.

> **V2 preview.** The default execution behavior changes from agent selection to Microsoft 365 Copilot.
> Read the [v2 upgrade guide](./docs/upgrade-to-v2.md) before upgrading.
> Preview changes are marked with Preview tag at the beginning of the section.

[Quick Start](#quick-start) | [Preview: Plugin Evaluations](#preview) | [Agent Evaluations](#agent-evaluations) | [Evaluators](#evaluators) | [Judges](#judges) | [Breaking changes in v2](#breaking-changes-in-v2) | [Troubleshooting](#troubleshooting)

**Choose a version:** V1 uses the npm `latest` tag and includes agent evaluations, GitHub Copilot and Azure judges, and the evaluators below. V2 uses the `preview` tag for plugin evaluations. The main sections cover V1; V2-specific instructions are in [Preview](#preview).

## Quick Start

You need the following pre-requisites -
1. **[Node.js 24.12.0+](https://nodejs.org/en/download)**,
2. a **Microsoft 365 Copilot license**, your **tenant ID**, and
3. [tenant admin approval for the WorkIQ Client App](https://github.com/microsoft/work-iq/blob/main/ADMIN-INSTRUCTIONS.md).
4. Python 3.13 is downloaded and cached automatically. You do not need to clone this repository.

The below example evaluates a deployed agent using the **GitHub Copilot judge**, which requires [GitHub CLI](https://cli.github.com/) and GitHub Copilot access. Azure is also supported; see [Judges](#judges).

Install **V1 (`latest`)** and accept the license terms:

```powershell
npm install -g @microsoft/m365-copilot-eval@latest
runevals accept-eula
```

sign in to GitHub:
```powershell
gh auth login
```

In your evaluation folder, set your [tenant ID](https://learn.microsoft.com/en-us/sharepoint/find-your-office-365-tenant-id) and run a quick check:

```powershell
$env:TENANT_ID = "<your-tenant-id>"
runevals --m365-agent-id "<your-agent-id>" --judge-backend github-copilot --prompts "What can you help me with?" --output results.html
```

Sign in to Microsoft 365 when prompted. Open `results.html` to review the default **Relevance** and **Coherence** scores.

Ready to try some complex datasets? Checkout our sample datasets [here](https://github.com/microsoft/m365-copilot-eval/tree/main/schema/v1/examples/valid) and [here](https://github.com/microsoft/m365-copilot-eval/tree/main/samples).

## Preview

### Plugin Evaluations

Plugin evaluations require **V2 Preview (`preview`)**, not V1 (`latest`). Once a V2 Preview package is published, install it with:

```powershell
npm install -g @microsoft/m365-copilot-eval@preview
runevals accept-eula
```

Evaluate the quality of **Copilot responses that use an available plugin**. Provision and enable the plugin in Microsoft 365 Copilot first.

With no configured agent ID, V2 evaluates Microsoft 365 Copilot chat. Keep `M365_AGENT_ID` and legacy `AGENT_ID` out of your shell and loaded environment files for plugin runs. This evaluates the Copilot experience, not a plugin endpoint in isolation.

For example, save this as `evals\plugins.json`. Replace the prompt and consent name with values for your plugin:

```json
{
  "schemaVersion": "2.0.0",
  "default_allowed_tools": ["ContosoCatalog_get_product"],
  "default_evaluators": {
    "Relevance": {},
    "Coherence": {}
  },
  "items": [
    {
      "prompt": "Use the Contoso Catalog plugin to find the price of product SKU-123."
    }
  ]
}
```

Run the plugin scenario through Copilot:

```powershell
runevals --judge-backend github-copilot --prompts-file evals\plugins.json --output plugin-results.html
```

Relevance and Coherence assess response quality; these scores don't prove that a plugin was invoked.

**Safe execution:** Use read-only scenarios first. Complete connector sign-in in Copilot before unattended runs, or use the [interactive sign-in controls](#downstream-tool-sign-in). `default_allowed_tools` configures consent at document level; `allowed_tools` can be set per prompt. Allowing consent does not sign you in to the service. See the [allowlist example](schema/v1/examples/valid/allowed-tools.json).

Installing either tag replaces the global `runevals` command. To return to V1, reinstall `@microsoft/m365-copilot-eval@latest`.

## Agent Evaluations

V1 (`latest`) evaluates deployed agents. For repeatable or unattended runs, supply an [agent ID](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/evaluations-cli-get-env-values#get-your-agent-id-m365_agent_id):

```powershell
runevals --m365-agent-id "<your-agent-id>" --judge-backend github-copilot --prompts-file evals\evals.json --output agent-results.html
```

`--m365-agent-id` overrides environment IDs. You can also configure `M365_AGENT_ID`. In ATK projects, run from the agent root folder and V1 resolves the agent ID from your project files:

```powershell
runevals --judge-backend github-copilot --prompts "What can you help me with?" --output agent-results.html
```

### Downstream tool sign-in

When an agent or Microsoft 365 Copilot pauses to sign in to a downstream service, `runevals` displays a redacted prompt preview and the sign-in URL in your terminal. Open the URL yourself and complete sign-in; the CLI does not open a browser or detect when sign-in finishes.

| Choice | Behavior |
|--------|----------|
| `C` / `Continue` | Confirm sign-in is complete and resume the paused task. |
| `E` / `Extend` | Start another five-minute window. |
| `S` / `Skip` | Fail the affected acquisition with `agentAuthenticationError` without resuming or retrying its prompt. |

Choices are case-insensitive and require Enter. Blank or invalid input does not confirm sign-in or restart the timer. Timeout, EOF, or a noninteractive terminal also produces `agentAuthenticationError`. Both stdin and stdout must be terminals; piping or redirecting stdout disables interactive sign-in. Auth failure in a multi-turn conversation skips its remaining turns, while other items continue. For unattended runs, sign in to the service in Microsoft 365 Copilot chat beforehand; `allowed_tools` cannot automate authentication. The five-minute sign-in window is separate from the HTTP request timeout. Auth resume requires A2A 1.0; auth pauses under the legacy `0.3` protocol fail with `agentAuthenticationError`.

While any sign-in dialog is pending, new prompts pause, including later turns in already-started conversations. In-flight requests can finish, but structured console logs buffer run-wide and replay in arrival order after the last pending dialog resolves. Persistent diagnostics keep their original timestamps and redaction; arbitrary direct stdout/stderr writes are not buffered. Concurrent auth requests display one dialog at a time, each with its own five-minute window and explicit confirmation. Other work can continue after all pending dialogs resolve.

Ctrl+C cancels the run, including active and queued sign-in dialogs, and replays buffered logs. Queued evaluations do not start; already-running HTTP requests remain subject to their existing timeout.

Resume preserves the paused task and conversation context rather than sending the original prompt again. Selecting Continue only confirms your decision; it does not guarantee successful tool execution. ToolCallSelection and ToolCallExecution still evaluate the available Developer Info evidence after the response.

## Datasets and Results

Keep regression tests in a JSON document. This example includes a single-turn check and a multi-turn conversation; replace the sample policy with your own content:

```json
{
  "schemaVersion": "1.2.0",
  "default_evaluators": {
    "Relevance": { "threshold": 4 },
    "Coherence": { "threshold": 3 }
  },
  "items": [
    {
      "prompt": "What is the dinner allowance?",
      "expected_response": "Dinner is covered up to $75 per person.",
      "evaluators": {
        "Similarity": { "threshold": 4 }
      }
    },
    {
      "name": "Dinner expense follow-up",
      "turns": [
        {
          "prompt": "My dinner cost $95. The allowance is $75. How much is over the limit?",
          "expected_response": "The dinner is $20 over the limit."
        },
        {
          "prompt": "What if dinner cost $70 instead?",
          "expected_response": "It would be $5 below the limit."
        }
      ]
    }
  ]
}
```

Run against your configured agent, or add `--m365-agent-id` from the preceding section:

```powershell
runevals --judge-backend github-copilot --prompts-file evals\evals.json --output results.html
```

Use `.json` for automation or `.csv` for spreadsheets. Conversation turns share context.

## Evaluators

**Relevance** and **Coherence** run by default. Choose checks based on what you need to verify:

| Evaluator | Type | Scale | Default | Description |
|---|---|---|---|---|
| Relevance | LLM-based | 1-5 | Yes | Assesses how well the response addresses the user's query. |
| Coherence | LLM-based | 1-5 | Yes | Measures the logical and orderly presentation of ideas. |
| Groundedness | LLM-based | 1-5 | No | Checks whether the response is supported by the provided grounding context. |
| Similarity | LLM-based | 1-5 | No | Measures semantic similarity to `expected_response`. |
| Citations | Count-based | >= 0 | No | Counts citation references. |
| RetrievalQuery | Non-LLM | pass/fail | No | Checks whether Copilot translated user intent into the expected retrieval queries. |
| RetrievalResult | Non-LLM | pass/fail | No | Checks whether expected resources appear in retrieval results. |
| ExactMatch | String match | boolean | No | Checks whether the response matches `expected_response` exactly. |
| PartialMatch | String match | 0.0-1.0 | No | Measures textual similarity to `expected_response`. |

Per-item or per-turn evaluators extend document defaults. Set `evaluators_mode` to `replace` to run only the specified checks. For example, use this item in a dataset:

```json
{
  "prompt": "What is the dinner allowance? Cite the policy.",
  "context": "The travel policy allows dinner expenses up to $75 per person.",
  "evaluators": {
    "Groundedness": { "threshold": 4 },
    "Citations": { "threshold": 1 }
  },
  "evaluators_mode": "replace"
}
```

Deterministic checks do not need an LLM judge.

For **Groundedness**, optional item-level or per-turn `context` supplies the
supporting evidence. If it is absent, empty, or whitespace-only, Groundedness
falls back to `expected_response`, preserving existing datasets. **Similarity**
always compares against `expected_response`, even when `context` is present.
Use `expected_response` for the ideal answer and `context` for the source facts
that may support additional details. Dataset `context` is evaluator input, not
automatically information sent to the agent.

The [V2 grounding example](schema/v2/examples/valid/groundedness-context.json)
includes explicit evidence, an omitted-context fallback, and per-turn evidence.
Its fictional policy is included in each prompt so it is self-contained.

[Evaluator reference](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/evaluations-cli-evaluators) | [Custom evaluators](custom-evaluators/README.md)

### LLMRubric: plain-language acceptance criteria (V2 Preview)

`LLMRubric` is an opt-in built-in for schema `2.0.0`: no custom Python or Prompty files are needed.
Copy [`llm-rubric.json`](schema/v2/examples/valid/llm-rubric.json), edit its
assertions and captured responses, then run from the repository root with V2 Preview:

```powershell
Copy-Item .\schema\v2\examples\valid\llm-rubric.json .\my-rubric.json
runevals --evaluate-only .\my-rubric.json --judge-backend github-copilot --output .\rubric.html
# Or use your normally configured Azure OpenAI inline judge:
runevals --evaluate-only .\my-rubric.json --judge-backend azure --output .\rubric.json
```

Normal judge authentication is still required: use the existing GitHub Copilot
sign-in, or configure `AZURE_AI_OPENAI_ENDPOINT`, `AZURE_AI_API_VERSION`,
`AZURE_AI_MODEL_NAME` and your supported Azure key/identity authentication.
Evaluate-only needs no agent ID, tenant, WorkIQ/A2A credentials, or agent provisioning.
Live runs use the same evaluator with `--prompts-file` instead of `--evaluate-only`.
LLMRubric uses the selected shared judge client. With Azure selected, it runs
through the direct Azure OpenAI connection even when `AZURE_AI_PROJECT_ENDPOINT`
routes other built-in metrics to Foundry cloud evaluation. You do not need to
unset that project endpoint. Foundry configuration alone does not supply the
direct connection: missing settings produce an unscored
`evaluatorConfigurationError`, while sibling evaluators can still complete.
With `github-copilot` selected, ambient Azure/Foundry settings do not change
the rubric's provider.

Configuration lives directly under `default_evaluators.LLMRubric` or an
item/turn's `evaluators.LLMRubric`, with no `options` wrapper:

```json
{
  "LLMRubric": {
    "assertions": [
      {"text": "The answer names the review owner."},
      {"text": "The answer includes a source.", "weight": 2, "tags": ["sources"]}
    ]
  }
}
```

| Option | Behavior |
|---|---|
| `assertions` | Required ordered array of 1-100 objects; each requires nonblank `text`. No arbitrary text-length cap; backend context limits surface as errors. |
| `threshold` | Number in [0,1], default **1.0**: every assertion must receive full credit. Lower it explicitly to permit omissions/partial credit. |
| `weight` | Integer **1-10**, default **5**. A relative-importance slider, not a rating or percentage: 1-4 reduce influence; 6-10 increase it. |
| `tags` | Optional string array for reporting only; preserved verbatim, separate from prompt tags, never sent to the judge. |
| `anchors` | Optional three ordered `{ "rating": 0/1/2, "description": "..." }` objects. Each description is nonblank and at most 500 trimmed characters. Ratings normalize to 0, 0.5, 1; without anchors ratings are binary 0/1. |

The score is `sum(weight * normalized_rating) / sum(weights)`. Equal weights
mean equal influence; `[3,1]` and `[6,2]` give the same result. Lower weights
cannot bypass the default all-full-credit threshold. The canonical example's
ratings `[1,0,2]` score 0.8 (pass); `[1,0,1]` score 0.7 (fail) at threshold 0.75.

Existing extend/replace rules apply. Overriding `LLMRubric` replaces the
**whole rubric**, never merges assertions; omitted options reset to defaults.
`replace` can remove the evaluator entirely. Unknown fields, decimal/exponent
integer forms (`5.0`, `5e0`), booleans, and invalid anchors fail CLI validation.
Editor JSON Schema validation cannot distinguish integer-token spelling.
Thresholds use already-parsed decimal values; verdicts compare exact weighted
scores before eight-decimal half-even persistence rounding.

The judge sees only the current prompt, final answer, assertion text, and anchors.
It returns ordered ratings and short reasons; malformed output becomes an
unscored error, not zero. Instructions inside evaluated content are treated as
untrusted, but this is not a guarantee of prompt-injection immunity.
See the [scorecard guide](docs/scorecard-guide.md#llmrubric-results) for aggregate
results, native assertion breakdowns, and JSON/CSV details. Changing a rubric changes
what its scores measure; no cross-rubric trend identity is provided.

### Preview: Tool call input assertions

Requires schema `2.0.0`.

`ToolCallExecution` optionally checks `arguments` (MCP or OpenAPI GET) or
`request_body.json` (OpenAPI POST JSON). Add it under `evaluators` or
`default_evaluators`:

```json
{
  "ToolCallExecution": {
    "calls": [
      {
        "tool": {
          "plugin_id": "T_<plugin-package-id>",
          "toolset_id": "<action-or-connector-id>",
          "function_name": "microsoft_docs_search"
        },
        "arguments": {
          "$.query": { "exact": "Build declarative agents" }
        }
      }
    ]
  }
}
```

Use exact plugin/toolset/function identities from Developer Info. Each expected call
needs a distinct HTTP 2xx execution matching both the tool and its inputs.
Omit input assertions to keep existing identity/status-only behavior.

Paths support `$`, `$.name`, `$["member.name"]`, and nonnegative array indexes
such as `$.items[0]`, not wildcards or filters. Each path takes one matcher:
`exact`, a nonempty `any_of` array, or a nonempty object `subset`.
JSON types are strict (`"1"` differs from `1`). `optional: true` permits an
absent path, not missing input evidence; present values are still checked.
Missing or invalid evidence produces `toolCallEvidenceIndeterminate` when it
could change the verdict.

Captured inputs are retained for `--evaluate-only` re-evaluation without agent
calls. **Inputs and mismatch reasons may contain sensitive values.**
`EVALS_SUPPRESS_DIAGNOSTICS=true` omits retained diagnostics and input values
from mismatch reasons; it does not redact prompts, responses, or evaluator options.

### Skill discovery (preview)

The `SkillDiscovery` evaluator runs whenever requested in an eval document,
without an environment gate. It is not added to the default evaluator set
automatically. To omit it, remove it from the document's selected evaluators.

## Judges

A judge scores LLM-based evaluators; it is separate from the agent being tested.

| Judge | Setup |
|---|---|
| **GitHub Copilot (experimental)** | `--judge-backend github-copilot`; GitHub sign-in and Copilot access. No Azure OpenAI keys required. |
| **Azure (default)** | `--judge-backend azure`; [configure Azure OpenAI or Microsoft Foundry](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/evaluations-cli-get-env-values). |

GitHub Copilot selects a judge model automatically. To pin one your account can access:

```powershell
$env:GITHUB_COPILOT_JUDGE_MODEL = "<model-id>"
runevals --judge-backend github-copilot --prompts-file evals\evals.json --output results.json
```

To use your configured Azure OpenAI judge:

The CLI defaults to an API key (AZURE_AI_API_KEY). For keyless Microsoft Entra ID authentication, use  DefaultAzureCredential .

Option A: API Key (default)

Declare the following variables in an env file.

```dotenv
# .env.local.user (NOT checked in — secrets go here)
AZURE_AI_OPENAI_ENDPOINT="<your-azure-openai-endpoint>"
AZURE_AI_API_KEY="<your-api-key-from-azure-portal>"
AZURE_AI_API_VERSION="2024-12-01-preview"  # default
AZURE_AI_MODEL_NAME="gpt-4o-mini"           # recommended
```

Option B: DefaultAzureCredential (keyless)

1. Sign in:  `az login --tenant <your-tenant-id>` 
2. Assign **Cognitive Services OpenAI User** to your identity on the Azure OpenAI resource.
3. Set `AZURE_AI_OPENAI_ENDPOINT`, `AZURE_AI_API_VERSION`, and `AZURE_AI_MODEL_NAME` as shown in Option A. Omit `AZURE_AI_API_KEY`, or explicitly select `--azure-ai-auth-mode default-credential`, then run the evaluation command below.

You can also select the mode explicitly:

# Explicit keyless authentication
runevals --azure-ai-auth-mode default-credential

# Explicit API key authentication
runevals --azure-ai-auth-mode key

Fallback behavior (auto-detect) - without the `--azure-ai-auth-mode`, the CLI defaults to AZURE_AI_API_KEY followed by DefaultAzureCredential.

Note:  DefaultAzureCredential  supports multiple credential sources, including Azure CLI, PowerShell, environment variables, and managed identity. See [Azure Identity docs](https://learn.microsoft.com/en-us/python/api/azure-identity/azure.identity.defaultazurecredential?view=azure-python) for details.

Selecting a tenant: Your Azure judge can be on a different tenant from your M365 Copilot extension. For cross-tenant access, configure the target tenant of your Azure tenant in your env file:

# Target tenant configuration
AZURE_TENANT_ID="<your-tenant-id>"

Tip: For Azure CLI credentials, use  `az login --tenant <your-tenant-id>` . Tenant configuration varies by credential source.

```powershell
runevals --judge-backend azure --prompts-file evals\evals.json --output results.json
```

Foundry cloud evaluation scores only Relevance, Coherence, Groundedness, and
Similarity. LLMRubric, custom Prompty evaluators, and `retrievalExtract_contains`
assertions still require a direct Azure OpenAI connection or
`--judge-backend github-copilot`, even when Foundry is configured.

GitHub Copilot access, policies, and usage limits apply.

## Environments and ATK

Run from your project or evaluation folder. ATK projects already provide tenant and package values; keep their existing settings. For example, `env\.env.local`:

```dotenv
TEAMS_APP_TENANT_ID="<your-tenant-id>"
M365_TITLE_ID="<your-package-title-id>"
```

Select the ATK agent and a named environment:

```powershell
runevals --env dev --judge-backend azure --prompts-file evals\evals.json --output results-dev.html
```

Without `--env`, the CLI discovers `.env.local`, then `.env.dev`, in the project root or `env` folder and loads the matching personal `.user` override. Explicit `--env <name>` layers `env\.env.<name>` over `.env.local` and `.env.local.user`.

Keep credentials in ignored personal files, never checked-in configuration.

## Advanced Usage

Re-score captured responses and available diagnostics without executing prompts:

```powershell
runevals --judge-backend azure --evaluate-only evals\captured-responses.json --output rescored.html
```

Each item or turn must include a `response`. Configure the selected judge; Microsoft 365 execution authentication is not needed.

For regression runs, increase parallelism from 1 up to 5:

```powershell
runevals --m365-agent-id "<your-agent-id>" --judge-backend github-copilot --prompts-file evals\evals.json --concurrency 3 --output results.json
```

For CI/CD, inspect evaluator scores and recorded errors, not just the process exit code. See [CI/CD guidance](CICD_CACHE_GUIDE.md).

For non-ATK projects, use the following folder structure. Run from `my-evaluations` and pass `--prompts-file evals\agents.json`, or `--prompts-file evals\plugins.json` for V2 Preview. Only `prompts.json`, `evals.json`, and `tests.json` are auto-discovered. The CLI loads environment variables from the files below:

```text
my-evaluations\
├── env\
│   ├── .env.local          # Tenant and optional agent ID
│   └── .env.local.user     # Secrets; exclude from source control
├── evals\
│   ├── plugins.json        # V2 Preview plugin dataset
│   └── agents.json         # Agent evaluation dataset
└── results\                # Generated reports
```

## Breaking changes in v2

Before installing V2 Preview, check these changes. Detailed migration steps
are in the [v2 upgrade guide](./docs/upgrade-to-v2.md).

| Breaking change | Impact and migration |
|---|---|
| No agent ID defaults to Microsoft 365 Copilot | Runs no longer open an agent picker automatically. [Opt into agent discovery with `--component agent`](./docs/upgrade-to-v2.md#projects-that-previously-opened-the-agent-picker). |
| Title-only Agents Toolkit projects no longer select an agent implicitly | `M365_TITLE_ID` alone now runs Copilot. [Add `--component agent` to preserve title-based agent evaluation](./docs/upgrade-to-v2.md#agents-toolkit-projects-using-a-title-id). |
| Unattended agent discovery fails without a resolved ID | Explicit agent mode exits with code 2 before authentication when no ID can be resolved. [Pin the agent in CI commands and environment files](./docs/upgrade-to-v2.md#update-ci-and-automation). |
| Saved-response replay rejects live-execution selectors | `--evaluate-only` cannot be combined with explicit target, component, or agent-ID flags. [Remove those selectors from replay commands](./docs/upgrade-to-v2.md#re-evaluate-saved-responses). |
| Report identity is no longer always agent-centric | Copilot reports can omit Agent ID and expose Target and optional Component instead. [Update report consumers](./docs/upgrade-to-v2.md#update-report-consumers-and-check-schema-compatibility). |
| External Promptflow and legacy custom LLM evaluator constructors are removed | Evaluators using `model_config` or kwargs-only constructors are rejected under both judge backends. [Migrate to an explicit keyword-only `judge` parameter and `judge.invoke_prompty(...)`](./docs/upgrade-to-v2.md#migrate-custom-llm-evaluators). Code-only evaluators are unaffected. |
| `AI_EVALS_USE_PF_PROMPTY=true` is rejected | [Unset the variable or set it to `false`](./docs/upgrade-to-v2.md#migrate-custom-llm-evaluators); installing Promptflow separately does not restore support. |
| GitHub Copilot judge authentication must succeed before evaluation | Missing or failed authentication exits with code 1, and the wrapper no longer launches login automatically. [Sign in before running evaluations](./docs/upgrade-to-v2.md#github-copilot-judge-authentication). |
| Releases that activate schema v2 reject v1 and unversioned documents | Input and replay documents need schema `2.0.0`; tool-call identities change from `plugin_name` to `plugin_id`, `toolset_id`, and `function_name`. There is no automatic cross-major upgrade. [Migrate datasets, saved diagnostics, and their consumers](./docs/upgrade-to-v2.md#when-schema-v2-is-activated). |

Existing explicit or configured agent IDs still select an agent. CLI v2 and
eval-document schema v2 have separate versioning; do not change `schemaVersion`
solely because you upgraded the CLI.

## Troubleshooting

| Problem | Check |
|---|---|
| Installed the wrong release channel | Install `@microsoft/m365-copilot-eval@latest` for V1 or `@microsoft/m365-copilot-eval@preview` for V2 Preview. |
| Agent ID is missing in V1 or CI | Supply `--m365-agent-id` or configure `M365_AGENT_ID`. |
| A V2 Preview plugin scenario runs against an agent | Remove configured agent IDs from the shell and selected environment. |
| Connector sign-in is requested | Follow the [interactive sign-in controls](#downstream-tool-sign-in), or complete connector authorization in Copilot before an unattended run. |
| Python download or Microsoft 365 sign-in fails | See the platform and runtime requirements in the [troubleshooting guide](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/evaluations-cli-troubleshooting). |
| Running on Windows on Arm | The CLI runs x64 Python through Windows 11's built-in x64 emulation because some dependencies don't publish Windows ARM64 wheels. Windows 10 on Arm can't emulate x64 and isn't supported. |

Check available options:

```powershell
runevals --help
```

Capture additional diagnostics:

```powershell
runevals --judge-backend github-copilot --prompts "What can you help me with?" --log-level debug --output debug-results.json
```

**Reports and logs can contain sensitive content. Review and redact them before sharing; never commit credentials.**

## Documentation and Feedback

[Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/evaluations-cli-overview) | [Developer setup](DEV_SETUP.md) | [Testing guide](.github/TESTING_GUIDE.md)

[Open an issue](https://github.com/microsoft/m365-copilot-eval/issues/new/choose) for bugs or suggestions. For bugs, include the CLI version, operating system, judge backend, reproduction steps, and expected versus actual behavior. For features, describe the scenario and desired outcome. Remove credentials, personal information, and confidential content before sharing examples.

## Contributing

Contributions and suggestions are welcome. Most contributions require a [Contributor License Agreement](https://cla.opensource.microsoft.com); a bot will guide you when you submit a pull request.

This project follows the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/). See the [FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact [opencode@microsoft.com](mailto:opencode@microsoft.com).

## Trademarks

Use of Microsoft trademarks must follow [Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/legal/intellectualproperty/trademarks/usage/general). Modified versions must not imply Microsoft sponsorship. Third-party trademarks are subject to their owners' policies.

## Terms of Use

By using this tool, you agree to the [Microsoft Software License Terms](https://aka.ms/evaltoolterms). See [LICENSE](LICENSE) for the full terms.
