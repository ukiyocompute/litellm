# Ukiyo catalog UI verification

Candidate commit: e89bed05f64d2b15cedfa16e2c21e76c66cc0613 in BerriAI/litellm PR #58065.
Baseline commit: 4ecf8d5373556b92cc524bb4c5ae42c59bae6ebe.

Both the dashboard and proxy run from the submitted checkout. The only product difference between these revisions is the catalog JSON entry. The before leg uses the baseline registry JSON with the same built dashboard, proxy source, configuration, local database, and browser URL. The after leg restores the committed candidate JSON and restarts the proxy to clear its catalog cache.

Build the dashboard from `litellm/ui/litellm-dashboard` with `npm ci --no-audit --no-fund` and `npm run build`. Install the checkout with `uv sync --frozen --extra proxy --group proxy-dev`, then run `python litellm/scripts/prisma_generate_if_needed.py`. Copy the built `out` directory to a writable runtime directory and point `LITELLM_UI_PATH` at it.

Use a dedicated local PostgreSQL database, an empty home directory without Ukiyo credentials, and these private environment variables: `LITELLM_MASTER_KEY`, `UI_USERNAME`, `UI_PASSWORD`, and `DATABASE_URL`. Set `LITELLM_ENABLE_MCP_STDIO=true`, `LITELLM_LOCAL_MODEL_COST_MAP=True`, and `DO_NOT_TRACK=true`. Do not supply a Ukiyo account token.

The test configuration is:

```yaml
model_list: []
general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
  store_model_in_db: true
```

Run from the checkout root:

```bash
.venv/bin/python litellm/proxy/proxy_cli.py \
  --config /PATH/TO/qa-config.yaml \
  --host 127.0.0.1 --port 4011 --num_workers 2 \
  --detailed_debug --reload --use_v2_migration_resolver
```

This exercises a local installation without Redis. No model routing, spend counters, or multi-worker consistency is being changed or claimed. The baseline started two worker processes (31835 and 31836). The proxy warns that failed UI login throttles are per worker without Redis; this is an isolated local catalog test and does not validate shared counters. The migration-resolver flag is deprecated and has no effect in this revision. Detailed logs and login secrets remain private; publish only reviewed screenshots and public availability data.

At `http://localhost:4011/ui/mcp-servers/`, log in, click **+ Add New MCP Server**, and search **Ukiyo**. Capture the empty baseline result. Restore the candidate registry and restart, repeat the same search, select **Ukiyo**, and capture the populated form. For the read-only connection check, replace the token placeholder with an empty string, save, open MCP Tools, and call only `list_compute_offers` with no parameters. Do not call any rental or funding tool.

This is source-revision validation, not evidence of a public LiteLLM release. A prior paid lifecycle test is separate and is not rerun here.

## Observed results, 11 December 2026

Dashboard production build passed. Before: searching Ukiyo shows No servers found. After: Ukiyo appears under Cloud; selecting it prepopulates stdio, npx, pinned package 0.2.3 and the scoped-token placeholder. Saving with an empty token succeeds. MCP Tools discovers 15 tools. Calling list_compute_offers with no parameters succeeds in 2.12 seconds and returns 10 public offer groups, including one RTX 4090 at 84 USD cents/hour. Prices and availability are snapshots, not guarantees. No rental, funding, account or credential tool was called.

Screenshots: before.png, after.png, prefill.png, stdio-prefill.png, live-offers.png. Images are genuine UI captures reviewed for secrets; no credentials were entered or exposed. The dashboard displays the source version 1.115.0; that label does not establish a public release containing this preset. After workers: 33331 and 33332. Both legs used two workers and no Redis.
