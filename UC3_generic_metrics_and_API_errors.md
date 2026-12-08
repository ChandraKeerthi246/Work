# UC3 lambdas: generic metrics + API Gateway 4xx/5xx (Dec 8, 2026)

UC3 = same endpoint for BAU and CDB Mod; only the caller differs. These tiles show totals per lambda (all callers). Not run yet.

## Step 1: find the API Gateway names (run once)
API Gateway metrics are per API (custom device), not per lambda. Exact gateway names are not known yet, so look them up instead of guessing:
```
fetch dt.entity.custom_device, from: now()-30d
| filter contains(entity.name, "DC-") and (contains(entity.name, "AccArrRpt") or contains(entity.name, "CreditCardArrangement") or contains(entity.name, "DebitCardArrangement") or contains(entity.name, "PAR") or contains(entity.name, "PartyArRole") or contains(entity.name, "ProductsV3") or contains(entity.name, "RetrieveParty"))
| fields entity.name
| sort entity.name asc
```
Fill each `api="..."` below with the matching name. If several lambdas share one gateway, they will show the same 4xx/5xx (the gateway total).

## Step 2: tile query (requests, avg, P90 + API 4xx/5xx)
```
// UC3 lambdas - generic service metrics + API Gateway errors
// Requests/avg/P90 = dt.service.request.* (all callers). Response time microseconds -> ms.
// 4xx/5xx = cloud.aws.api_gateway.* on the API in front of the lambda (per API, not per lambda)
data
  record(lambda="DC-AccArrRpt-CDK-cellAcct-getArrRptBIAN-prd-epc40n1-cc1", api="<gateway>"),
  record(lambda="DC-CreditCardArrangementReport-AccountLambda-prd-epc40n1-cc1", api="<gateway>"),
  record(lambda="DC-CreditCardArrangementReport-CustomerLambda-prd-epc40n1-cc1", api="<gateway>"),
  record(lambda="DC-CreditCardArrangementReport-OfferLambda-prd-epc40n1-cc1", api="<gateway>"),
  record(lambda="DC-CreditCardArrangementReport-OwnerLambda-prd-epc40n1-cc1", api="<gateway>"),
  record(lambda="DC-DebitCardArrangementReport-AccountDetail-prd-epc40n1-cc1", api="<gateway>"),
  record(lambda="DC-DebitCardArrangementReport-CardAccDetail-prd-epc40n1-cc1", api="<gateway>"),
  record(lambda="DC-DebitCardArrangementReport-CardDetail-prd-epc40n1-cc1", api="<gateway>"),
  record(lambda="DC-DebitCardArrangementReport-LimitDetail-prd-epc40n1-cc1", api="<gateway>"),
  record(lambda="DC-PAR-CDB-CDK-GetFinancialSnapshot-prd-epc40n1-cc1", api="<gateway>"),
  record(lambda="DC-PartyArRole-CDK-Create-prd-epc40n1-cc1", api="<gateway>"),
  record(lambda="DC-PartyArRole-CDK-Delete-prd-epc40n1-cc1", api="<gateway>"),
  record(lambda="DC-PartyArRole-CDK-Retrieve-prd-epc40n1-cc1", api="<gateway>"),
  record(lambda="DC-PartyArRole-CDK-Update-prd-epc40n1-cc1", api="<gateway>"),
  record(lambda="DC-ProductsV3-cellAcct-Funds-Lambda-prd-epc40n1", api="<gateway>"),
  record(lambda="DC-ProductsV3-cellAcct-Retrieve-Lambda-prd-epc40n1", api="<gateway>"),
  record(lambda="DC-ProductsV3-cellAcct-Search-Lambda-prd-epc40n1", api="<gateway>"),
  record(lambda="DC-ProductsV3-cellAcct-SearchByHierarchy-Lambda-prd-epc40n1", api="<gateway>"),
  record(lambda="DC-RetrievePartyView-CDK-cellAcct-prd-epc40n1-Lambda", api="<gateway>")
| join [
    timeseries {
        cnt = sum(dt.service.request.count, scalar:true),
        rt  = avg(dt.service.request.response_time, scalar:true),
        p90 = percentile(dt.service.request.response_time, 90, scalar:true)
      }, by:{dt.service.name}
    | fields lambda = replaceString(dt.service.name, " in ca-central-1", ""), cnt, rt, p90
  ], kind:leftOuter, on:{lambda}, prefix:"svc."
| join [
    timeseries {
        a4   = sum(cloud.aws.api_gateway.4xx_error_sum, scalar:true),
        a5   = sum(cloud.aws.api_gateway.5xx_error_sum, scalar:true),
        acnt = sum(cloud.aws.api_gateway.count_sum, scalar:true)
      }, by:{dt.entity.custom_device}
    | fields api = entityName(dt.entity.custom_device), a4, a5, acnt
  ], kind:leftOuter, on:{api}, prefix:"gw."
| fieldsAdd
    Lambda = lambda,
    Requests = coalesce(svc.cnt, 0),
    `Avg Response Time (ms)` = round(coalesce(svc.rt, 0) / 1000.0, decimals:2),
    `P90 Response Time (ms)` = round(coalesce(svc.p90, 0) / 1000.0, decimals:2),
    `API Requests` = coalesce(gw.acnt, 0),
    `API 4xx` = coalesce(gw.a4, 0),
    `API 5xx` = coalesce(gw.a5, 0),
    `API 4xx %` = if(coalesce(gw.acnt, 0) > 0, round(100.0 * gw.a4 / gw.acnt, decimals:4), else: 0.0),
    `API 5xx %` = if(coalesce(gw.acnt, 0) > 0, round(100.0 * gw.a5 / gw.acnt, decimals:4), else: 0.0)
| fields Lambda, Requests, `Avg Response Time (ms)`, `P90 Response Time (ms)`, `API Requests`, `API 4xx`, `API 4xx %`, `API 5xx`, `API 5xx %`
| sort Requests desc
```

## Notes
- Without the gateway names filled in, the API columns show 0; the service columns still work.
- If `entityName()` gives a warning about the new Smartscape model, it still works (same warning as your HoldArrangement SLO tile).
- To show only lambdas with API errors, add `| filter `API 4xx` > 0 or `API 5xx` > 0` before the last `| fields`.
