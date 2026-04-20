# Domestic Stock WebSocket Audit (2026-04-20)

## Scope
- Official reference checked directly against `koreainvestment/open-trading-api` public repository paths:
  - `examples_llm/domestic_stock/*` (domestic real-time quote/execution notice functions)
  - `examples_user/domestic_stock/domestic_stock_examples_ws.py`
  - `examples_user/domestic_stock/domestic_stock_functions_ws.py`
  - `examples_llm/auth/auth_ws_token/*`
  - `examples_user/kis_auth.py`
  - `README.md` + `kis_devlp.yaml` (`my_htsid` and ws endpoints)
- Requested "our code" paths were **not found in this repository**:
  - `app/services/websocket/listener.py`
  - `app/brokers/session/quote_session.py`
  - `app/services/websocket/quote_subscription_builders.py`

## Official request shape (source of truth)

### 1) Execution websocket subscribe request
- Function: `ccnl_notice()`
- TR IDs:
  - real: `H0STCNI0`
  - demo: `H0STCNI9`
- `tr_key`: execution notice uses HTS ID (`trenv.my_htsid` in examples), not stock code.
- Request shape built by `ka.data_fetch(...)`:

```json
{
  "header": {
    "approval_key": "<approval_key>",
    "content-type": "utf-8",
    "tr_type": "1",
    "custtype": "P"
  },
  "body": {
    "input": {
      "tr_id": "H0STCNI0",
      "tr_key": "<my_htsid>"
    }
  }
}
```

### 2) Quote websocket subscribe request
- Functions:
  - `asking_price_krx()` -> `H0STASP0`
  - `ccnl_krx()` -> `H0STCNT0`
- `tr_key`: stock code (e.g., `005930`).
- Same outer shape as above (`header` + `body.input`).

### 3) Connection/auth
- Websocket approval key issuance: `POST /oauth2/Approval` (`auth_ws`).
- Websocket endpoint selection from config:
  - prod: `ops`
  - demo: `vops`
- Connect URL: `f"{getTREnv().my_url_ws}{api_url}"`; examples pass `api_url="/tryitout"`.

### 4) Control/ack and key/iv
- System/control message parser expects JSON:
  - `header.tr_id`, `header.tr_key`, `header.encrypt`
  - `body.rt_cd`, `body.msg1`
  - execution notice additionally returns `body.output.key` and `body.output.iv`.
- Raw market/notice frames are pipe-delimited (`0|...` / `1|...`).
- If `encrypt == "Y"`, payload is AES-CBC decrypted using received `key` + `iv`.

## Gaps vs requested local runtime code
Because the requested local files (`app/services/...`) do not exist in this checkout, exact line-level 1:1 diff against your runtime implementation could not be completed here.

## Most likely mismatch candidates (priority)
1. **Execution `tr_key` not HTS ID**
   - Official sample subscribes execution notice with `trenv.my_htsid`.
   - If a symbol/account/etc. is used instead, broker may accept socket but not send execution notice.

2. **Subscribe envelope shape mismatch**
   - Official schema is strictly `{"header":...,"body":{"input":{"tr_id":...,"tr_key":...}}}` with header keys `approval_key`, `custtype`, `tr_type`, `content-type`.
   - Any rename (`content_type`, nested mismatch, missing `input`) is high-risk for silent non-subscription.

3. **Approval key / ws endpoint mismatch**
   - Approval key comes from `/oauth2/Approval` and must be present in message header.
   - prod/demo ws URL must match approval/app key environment (`ops` vs `vops`).

## Minimal patch guidance (when applying to your runtime repo)
1. Execution subscribe builder:
   - force `tr_id` = `H0STCNI0` (prod) / `H0STCNI9` (demo)
   - force `tr_key` = configured `my_htsid`
2. Quote subscribe builder:
   - `tr_id` = quote TR (`H0STASP0` ask, `H0STCNT0` ccnl)
   - `tr_key` = stock code
3. Message serializer:
   - normalize to `header + body.input` exact structure and header key names
4. Control parser:
   - on `rt_cd == "0"` emit subscribe ack log
   - if `body.output.key/iv` exists, persist and log key/iv received

## Expected healthy logs after fix
- Execution path:
  - `first_message_received_raw`
  - `subscribe_ack_or_reject` (contains `rt_cd`, `msg1`, `tr_id`, `tr_key`)
  - `execution_key_iv_received` (for `H0STCNI0/9`)
  - `execution_raw_received` (encrypted/decrypted payload)
- Quote path:
  - subscribe ack log for quote TRs
  - then cache activity logs such as `cache_upsert` and subsequent `cache_hit`/`recheck_hit`

