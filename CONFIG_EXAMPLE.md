# DeepSQL 配置示例（阈值/资源/缓存/审计）

```yaml
model:
  provider: deepseek
  name: deepseek-v3.2
vector:
  provider: qdrant
  hnsw_m: 16
  ef_search: 128
  replicas: 2
embedding:
  model: text-embedding-3-large
mcp:
  timeout_seconds: 5
  retries: 2
  auth: bearer_token
  row_limit: 1000
  page_limit: 200
sandbox:
  cpu: 0.5  # vCPU
  memory_mb: 512
  timeout_seconds: 10
cache:
  similarity_threshold: 0.85
  ttl_minutes: 30
  eviction: lru
judge:
  mysql_rows_examined_limit: 1000000
  mysql_cost_limit: 1000000
  postgres_cost_limit: 500000
  allow_full_scan: false
observe:
  audit_retention_days: 90
  log_fields: [model_hash, tool, sql_hash, user_id, tenant_id, latency_ms, rows, error_code]
  alert_thresholds:
    e2b_timeout_rate: 0.01
    llm_error_rate: 0.01
    explain_reject_rate: 0.02
```
