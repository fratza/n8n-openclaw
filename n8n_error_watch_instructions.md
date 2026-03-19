Check n8n for the latest error executions for workflow meiUORZXINcqaHah (Ragbot |Testing Pre-fix Question).

Auth:
- Read API key from /data/.openclaw/workspace/secrets/n8n_token
- Use header: X-N8N-API-KEY: <token>
- Base URL: https://n8n.n-compass.online

Fetch:
- GET /api/v1/executions?workflowId=meiUORZXINcqaHah&status=error&limit=5

State:
- Store last alerted execution id in /data/.openclaw/workspace/n8n_error_watch_state.json as JSON: {"lastExecutionId":"<id>"}
- If state file missing, create it and set lastExecutionId to the newest error id without alerting (to avoid spam on first run).

Alerting:
- If there is a newer error execution id than lastExecutionId, send a Telegram message to the current chat with:
  - workflow name/id
  - execution id
  - startedAt/stoppedAt
  - error message (from execution detail)

Details:
- For the newest unseen error execution id, fetch GET /api/v1/executions/<id>?includeData=true
- Extract error message from data.resultData.error.message if available.

Noise:
- If no new errors, do not send anything.
