# Email Verifier

## Why teams choose Preternix Email Verifier

**From $0.29/1K emails checked, all-in, $0 start, no login.** One price per address, every check included. Call it by its Actor ID:

```python
run = client.actor("deepmine/email-verifier").call(run_input=run_input)
```

<!-- price-sync: actor=deepmine/email-verifier -->
| Price per 1,000 emails checked | Free | Starter | Scale | Business | Start fee |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Preternix Email Verifier** | **$0.39** | **$0.39** | **$0.35** | **$0.29** | **$0** |

| | Preternix Email Verifier |
| --- | --- |
| You are charged for | Each unique email checked |
| Free of charge | Duplicates and empty inputs |
| What you send | `emails` as a list, or `rawText` with pasted text or CSV |
| What you get | Syntax, domain typos, disposable and shared addresses, mail routing, SPF and DMARC |
| Not offered | Proof that a single mailbox exists |

USD, Apify Store list prices checked December 24, 2026. You need an Apify account and token to run it.

**Ready to import:** the [n8n workflow](n8n/workflow.json) and [MCP config](mcp/config.json) in this repo. More n8n, Make and MCP files are in [our templates](https://github.com/Preternix/apify-n8n-templates) and on [preternix.com](https://preternix.com/templates/).

Check email syntax, common typos, and domain mail records before importing a list. The examples call the hosted [Apify Actor](https://apify.com/deepmine/email-verifier) and return its default dataset as JSON.

> **Running 100k+ rows a month?** Email [enterprise@preternix.com](mailto:enterprise@preternix.com) for a free 1,000-row side-by-side test and a Business plan cost projection.

## Copy-paste quickstart

Each snippet runs [Email Verifier](https://apify.com/deepmine/email-verifier) by its permanent Actor ID, `57gcWiWYADBqIFIja`, which stays the same even if the Actor is renamed. `maxTotalChargeUsd` stops the run at $0.05, well above what this small test costs at the price above.

Copy your `APIFY_TOKEN` from the [Apify integrations settings](https://console.apify.com/settings/integrations) first.

**Python** (`pip install "apify-client>=2.5"`)

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("57gcWiWYADBqIFIja").call(  # Email Verifier
    run_input={
        "emails": ["info@example.com", "not-an-email"],
        "checkSmtp": False,
    },
    max_total_charge_usd=Decimal("0.05"),
)
if not isinstance(run, dict):  # apify-client 3 returns an object
    run = {"defaultDatasetId": run.default_dataset_id}
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

**Node.js or TypeScript** (`npm install apify-client`, save as `quickstart.mjs` or `quickstart.mts`)

```typescript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('57gcWiWYADBqIFIja').call( // Email Verifier
  {
    emails: ['info@example.com', 'not-an-email'],
    checkSmtp: false,
  },
  { maxTotalChargeUsd: 0.05 },
);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**cURL** (waits for the run, then prints the dataset as JSON)

```bash
curl -sS -X POST "https://api.apify.com/v2/acts/57gcWiWYADBqIFIja/run-sync-get-dataset-items?maxTotalChargeUsd=0.05" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"emails":["info@example.com","not-an-email"],"checkSmtp":false}'
```

**n8n** (copy the block, click the canvas, press Ctrl+V)

```json
{
  "nodes": [
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.apify.com/v2/acts/57gcWiWYADBqIFIja/run-sync-get-dataset-items?maxTotalChargeUsd=0.05",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpBearerAuth",
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "{\"emails\":[\"info@example.com\",\"not-an-email\"],\"checkSmtp\":false}",
        "options": {
          "timeout": 310000
        }
      },
      "id": "fc588a3d-ef88-58aa-86e8-7af798d29224",
      "name": "Email Verifier",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        0,
        0
      ]
    }
  ],
  "connections": {}
}
```

Open the node and create a **Bearer Auth** credential with your Apify token. Every result row becomes one n8n item.

**Make** (add the **HTTP** app, module **Make a request**)

| Setting | Value |
| --- | --- |
| URL | `https://api.apify.com/v2/acts/57gcWiWYADBqIFIja/run-sync-get-dataset-items?maxTotalChargeUsd=0.05` |
| Method | `POST` |
| Header | Name `Authorization`, value `Bearer YOUR_APIFY_TOKEN` |
| Body type | `Raw`, content type `JSON (application/json)` |
| Request content | `{"emails":["info@example.com","not-an-email"],"checkSmtp":false}` |
| Parse response | `Yes` |
| Timeout | `300` |

Add an **Iterator** on `Data` to get one bundle per row. The n8n node and the Make module wait up to 5 minutes. For longer runs, start the run with `/runs` and read its dataset when it has finished.

**Claude, Cursor and other MCP clients** (sign in to Apify when asked)

```json
{
  "mcpServers": {
    "apify-email-verifier": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=call-actor,deepmine/email-verifier"
    }
  }
}
```

`call-actor` is the tool that accepts a spend cap, so ask your assistant to cap the run at $0.05.

Ready inputs in [examples/presets](examples/presets), each checked against the Actor's input schema on December 24, 2026:

- [`quickstart.json`](examples/presets/quickstart.json): the input above, one address and one invalid entry, no mail server check.
- [`smtp-check.json`](examples/presets/smtp-check.json): three addresses with the mail server check turned on.
- [`pasted-text.json`](examples/presets/pasted-text.json): addresses pulled out of pasted text.

The same ID is on the Actor's **API** tab in Apify Console. The name `deepmine/email-verifier` works too (`deepmine~email-verifier` in REST URLs).

## Quick start

Set `APIFY_TOKEN` in your shell using your [Apify integrations settings](https://console.apify.com/settings/integrations). Run one example from the repository root. Each live invocation starts a separate run and may incur charges.

| Client | Install | Run |
| --- | --- | --- |
| [Python 3.11+](examples/python/run.py) | `python3 -m pip install 'apify-client>=2.5,<4'` | `python3 examples/python/run.py` |
| [Node.js 20+](examples/node/run.mjs) | `npm install --no-save --package-lock=false apify-client@2` | `node examples/node/run.mjs` |
| [curl 7.55+ and Bash](examples/curl/run.sh) | Use the system curl and Bash | `bash examples/curl/run.sh` |

Use `--dry-run` to print the input without installing the SDK, setting a token, or starting a run. To use your own input, pass its JSON file path as an argument. The SDK examples wait for the run to finish. For runs that could take more than five minutes, use an SDK or the [asynchronous runs API](https://docs.apify.com/api/v2/act-runs-post) instead of the synchronous HTTP request.

## Example input

Check two example inputs, one with valid syntax and one without. See the [Actor input form](https://apify.com/deepmine/email-verifier/input-schema) for more options.

```json
{
  "emails": [
    "info@example.com",
    "not-an-email"
  ],
  "checkSmtp": false
}
```

## Output fields

Selected dataset fields. Availability varies by record and input settings.

| Field | Meaning |
| --- | --- |
| `email` | Address as supplied |
| `normalizedEmail` | Normalized address when available |
| `status` | Verification status |
| `reason` | Explanation of the status |
| `isValidSyntax` | Whether the address has valid syntax |
| `hasMx` | Whether mail exchange records were found, when known |
| `isDisposable` | Whether the address uses a recognized disposable provider |

## Pricing

USD per 1,000 events, checked December 24, 2026. Your Apify plan sets the price. Check [current pricing](https://apify.com/deepmine/email-verifier/pricing) before running at scale.

| Event | Free | Starter | Scale | Business | Platinum | Diamond | When charged |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Email verification result | $0.39 | $0.39 | $0.35 | $0.29 | $0.29 | $0.29 | One result for each unique email checked. Duplicate entries and empty inputs are free. |

## SDK examples

The [Python](examples/python/run.py) and [Node.js](examples/node/run.mjs) scripts load [the example JSON](examples/input.json) and read the token from `APIFY_TOKEN`. These are the functions they use to start a run and read its dataset.

**Python**

```python
def run_actor(payload, token):
    from apify_client import ApifyClient

    client = ApifyClient(token=token)
    run = client.actor("deepmine/email-verifier").call(run_input=payload)
    # apify-client 3 returns the run as an object, older versions as a dict
    if run is not None and not isinstance(run, dict):
        run = {"status": run.status, "defaultDatasetId": run.default_dataset_id}
    if not run or run["status"] != "SUCCEEDED" or not run["defaultDatasetId"]:
        raise RuntimeError("Actor run did not succeed; check Apify Console.")
    return list(client.dataset(run["defaultDatasetId"]).iterate_items())
```

**Node.js**

```javascript
export async function runActor(payload, token) {
  const { ApifyClient } = await import('apify-client');
  const client = new ApifyClient({ token });
  const run = await client.actor("deepmine/email-verifier").call(payload);
  if (run?.status !== 'SUCCEEDED' || !run.defaultDatasetId) {
    throw new Error('Actor run did not succeed; check Apify Console.');
  }
  const dataset = client.dataset(run.defaultDatasetId);
  const records = [];
  for (let offset = 0; ; ) {
    const { items, total } = await dataset.listItems({ offset, limit: 1000 });
    records.push(...items);
    offset += items.length;
    if (items.length === 0 || offset >= total) return records;
  }
}
```

## MCP

Merge [mcp/config.json](mcp/config.json) into your MCP client configuration and replace `YOUR_APIFY_TOKEN` in your local copy. The [Apify MCP server](https://docs.apify.com/mcp) runs via `npx` with Node.js 22 or later.

```json
{
  "mcpServers": {
    "email-verifier": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server@0.23.0",
        "--tools",
        "deepmine/email-verifier",
        "--no-telemetry-enabled"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

Example prompt: Check the two sample addresses without SMTP and return their status and reason.

## n8n

Import [n8n/workflow.json](n8n/workflow.json). In **Run Actor**, select a Header Auth credential with header name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`, using your own token. Start the manual trigger to run the HTTP Request node and read the dataset.

## FAQ

**Does this confirm that a mailbox exists?**  
No. Hosted runs check syntax and domain signals; they cannot confirm individual mailboxes over SMTP.

**Can I preview the input without a run?**  
Yes. Append `--dry-run` to any command in the quick start.

The example code is available under the [MIT License](LICENSE).
