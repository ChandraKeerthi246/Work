# CDB Mod HTTP errors: trace IDs, trace links and logs

Scope: the 19 C40 lambdas of the Http status code split table (UC1, UC2, UC4), AccArrRpt excluded. Spans are kept 10 days; all three tiles read only the last 3 hours of failed requests to keep the scan small.

Before running: replace `<your-env>` with your environment id (the part before `.apps.dynatrace.com`). The record block is the same in all three; you can paste your own record block (with use_case, bau_lambda etc.) instead, only `lambda` and `endpoint` are used.

## Tile 1: Http status code split with failed trace IDs

One row per lambda with errors: 4xx, 5xx, and all failed trace IDs (arrays). Set the tile timeframe to Last 3 hours.

```
// Tile 1: Http status code split per Lambda - New (Ent-Secure), with failed trace IDs (last 3h)
// Set the tile timeframe to Last 3 hours so counts and trace IDs cover the same window
data
  record(lambda="epc40n1-cc1-prd-DC-AcctFundsTransferInstr-TransferFunds in ca-central-1", endpoint="/prd-DC-AccountFundsTransferInstruction/ent-secure/payment-initiation/account-funds-transfer-instruction"),
  record(lambda="epc40n1-cc1-prd-DC-FXRateCanadianRetail-GetFXRateInfo in ca-central-1", endpoint="/prd-DC-FXRateCanadianRetail/currency-exchange/foreign-exchange-rate/ca-retail/get"),
  record(lambda="DC-CardEvaluation-CDK-cellacct-Lambda-prd-epc40n1-cc1 in ca-central-1", endpoint="/prd-DC-CardEvaluation-CDK-cellacct/ent-secure/guideline-compliance/payment-card/card-evaluation/get"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-ArgmtPtyLambda in ca-central-1", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-products-and-services/party/arrangement-relationship-view/get"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-ArgmtRelLambda in ca-central-1", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-product-and-service-directories/parties/arrangement-relationship-view/get"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-PartiesAgtLmbd in ca-central-1", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-products-and-services/arrangement/party-relationship-view/get"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-PtyArgmtLambda in ca-central-1", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-products-and-services/arrangement/arrangement-relationship-view/get"),
  record(lambda="DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountriesByGroup in ca-central-1", endpoint="/prd-DC-CountryInquiry-cellAcct/public-reference-data-management/country-groups/"),
  record(lambda="DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountries in ca-central-1", endpoint="/prd-DC-CountryInquiry-cellAcct/public-reference-data-management/countries"),
  record(lambda="DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountryByISOCode in ca-central-1", endpoint="/prd-DC-CountryInquiry-cellAcct/public-reference-data-management/countries/"),
  record(lambda="DC-CrossBorderRemittanceInstruction-Lambda-prd-epc40n1-cc1 in ca-central-1", endpoint="/prd-DC-CrossBorderRemittanceInstruction/payment-initiation/cross-border-account-funds-transfer-instruction"),
  record(lambda="DC-CustProcedure-CDK-cellAcct-CustProcLambda-prd-epc40n1-cc1 in ca-central-1", endpoint="/ent-secure/contact-dialogue/interaction-point-procedures/get"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-AddInst in ca-central-1", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instruction"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-GetInst in ca-central-1", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-GetAllInst in ca-central-1", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/get"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-UpdateInst in ca-central-1", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-DeleteInst in ca-central-1", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/delete"),
  record(lambda="DC-SI-Reporting-prd-epc40n1-GetTransactions in ca-central-1", endpoint="/prd-DC-SI-Reporting/standing-order/scheduled-instruction/transactions/get"),
  record(lambda="DC-SI-Reporting-prd-epc40n1-GetChangeHistory in ca-central-1", endpoint="/prd-DC-SI-Reporting/standing-order/scheduled-instruction/change-history/get")
| join [
    timeseries cnt = sum(service.cdbmod.request_count_v2, scalar:true), by:{dt.service.name, extracted_endpoint, http.response.status_code}, filter: isNotNull(extracted_endpoint)
    | fields lambda = dt.service.name, ep = extracted_endpoint, code = toLong(http.response.status_code), cnt
  ], kind:leftOuter, on:{lambda}
| fieldsAdd hit = isNotNull(right.ep) and contains(right.ep, endpoint, caseSensitive:false)
| summarize {
    `4xx` = sum(if(hit and right.code >= 400 and right.code < 500, right.cnt, else: 0)),
    `5xx` = sum(if(hit and right.code >= 500, right.cnt, else: 0))
  }, by:{lambda, endpoint}
| filter `4xx` > 0 or `5xx` > 0
// failed requests (status >= 400) of the epc40n1 lambdas, last 3h; the metric has no trace ID, so spans are read here
| join [
    fetch spans, from: now() - 3h
    | filter span.kind == "server" and contains(faas.name, "epc40n1")
    | filter toLong(http.response.status_code) >= 400
    | fields lambda = concat(faas.name, " in ca-central-1"),
        ep = coalesce(request_attribute.Lambda_URI, `request_attribute.ReqAttr.Lambda_URI`, url.path, url.full),
        code = toLong(http.response.status_code),
        tid = toString(trace.id)
  ], kind:leftOuter, on:{lambda}, prefix:"t."
| fieldsAdd thit = isNotNull(t.ep) and contains(t.ep, endpoint, caseSensitive:false)
| summarize {
    `4xx` = max(`4xx`), `5xx` = max(`5xx`),
    t4 = collectDistinct(if(thit and t.code < 500, t.tid)),
    t5 = collectDistinct(if(thit and t.code >= 500, t.tid))
  }, by:{lambda}
| fieldsAdd t4 = arrayRemoveNulls(t4), t5 = arrayRemoveNulls(t5)
| fieldsAdd `Lambda` = replaceString(lambda, " in ca-central-1", ""), `Route` = "New (Ent-Secure)",
    `4xx trace IDs` = if(arraySize(t4) > 0, t4, else: "N/A"),
    `5xx trace IDs` = if(arraySize(t5) > 0, t5, else: "N/A")
| fields `Lambda`, `Route`, `4xx`, `5xx`, `4xx trace IDs`, `5xx trace IDs`
| sort `5xx` desc, `4xx` desc
```

## Tile 2: Failed traces drill-down (clickable trace link)

A dashboard table cannot make each ID inside an array a link, so this tile expands the arrays: one row per failed request, with a link built like the classic Services trace page (#trace;gtf=...;gf=all;traceId=...;timeframe=custom<from>to<to>;serviceId=SERVICE-...).

```
// Tile 2: Failed traces drill-down - one row per failed request (last 3h), with a clickable trace link
// Link = same pattern as the classic Services trace page (traceId + serviceId + 2-minute window around the request)
data
  record(lambda="epc40n1-cc1-prd-DC-AcctFundsTransferInstr-TransferFunds in ca-central-1", endpoint="/prd-DC-AccountFundsTransferInstruction/ent-secure/payment-initiation/account-funds-transfer-instruction"),
  record(lambda="epc40n1-cc1-prd-DC-FXRateCanadianRetail-GetFXRateInfo in ca-central-1", endpoint="/prd-DC-FXRateCanadianRetail/currency-exchange/foreign-exchange-rate/ca-retail/get"),
  record(lambda="DC-CardEvaluation-CDK-cellacct-Lambda-prd-epc40n1-cc1 in ca-central-1", endpoint="/prd-DC-CardEvaluation-CDK-cellacct/ent-secure/guideline-compliance/payment-card/card-evaluation/get"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-ArgmtPtyLambda in ca-central-1", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-products-and-services/party/arrangement-relationship-view/get"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-ArgmtRelLambda in ca-central-1", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-product-and-service-directories/parties/arrangement-relationship-view/get"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-PartiesAgtLmbd in ca-central-1", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-products-and-services/arrangement/party-relationship-view/get"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-PtyArgmtLambda in ca-central-1", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-products-and-services/arrangement/arrangement-relationship-view/get"),
  record(lambda="DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountriesByGroup in ca-central-1", endpoint="/prd-DC-CountryInquiry-cellAcct/public-reference-data-management/country-groups/"),
  record(lambda="DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountries in ca-central-1", endpoint="/prd-DC-CountryInquiry-cellAcct/public-reference-data-management/countries"),
  record(lambda="DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountryByISOCode in ca-central-1", endpoint="/prd-DC-CountryInquiry-cellAcct/public-reference-data-management/countries/"),
  record(lambda="DC-CrossBorderRemittanceInstruction-Lambda-prd-epc40n1-cc1 in ca-central-1", endpoint="/prd-DC-CrossBorderRemittanceInstruction/payment-initiation/cross-border-account-funds-transfer-instruction"),
  record(lambda="DC-CustProcedure-CDK-cellAcct-CustProcLambda-prd-epc40n1-cc1 in ca-central-1", endpoint="/ent-secure/contact-dialogue/interaction-point-procedures/get"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-AddInst in ca-central-1", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instruction"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-GetInst in ca-central-1", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-GetAllInst in ca-central-1", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/get"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-UpdateInst in ca-central-1", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-DeleteInst in ca-central-1", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/delete"),
  record(lambda="DC-SI-Reporting-prd-epc40n1-GetTransactions in ca-central-1", endpoint="/prd-DC-SI-Reporting/standing-order/scheduled-instruction/transactions/get"),
  record(lambda="DC-SI-Reporting-prd-epc40n1-GetChangeHistory in ca-central-1", endpoint="/prd-DC-SI-Reporting/standing-order/scheduled-instruction/change-history/get")
| join [
    fetch spans, from: now() - 3h
    | filter span.kind == "server" and contains(faas.name, "epc40n1")
    | filter toLong(http.response.status_code) >= 400
    | fields timestamp,
        lambda = concat(faas.name, " in ca-central-1"),
        ep = coalesce(request_attribute.Lambda_URI, `request_attribute.ReqAttr.Lambda_URI`, url.path, url.full),
        code = toLong(http.response.status_code),
        tid = toString(trace.id),
        sid = toString(dt.entity.service),
        ms = unixMillisFromTimestamp(timestamp)
  ], kind:inner, on:{lambda}
| filter contains(right.ep, endpoint, caseSensitive:false)
| fields
    `Time` = right.timestamp,
    `Lambda` = replaceString(lambda, " in ca-central-1", ""),
    `Status` = right.code,
    `Endpoint` = right.ep,
    `Trace ID` = right.tid,
    `Trace link` = concat("https://<your-env>.apps.dynatrace.com/ui/apps/dynatrace.classic.services/#trace;gtf=-3h;gf=all;traceId=", right.tid,
        ";timeframe=custom", toString(right.ms - 60000), "to", toString(right.ms + 60000),
        ";serviceId=", right.sid)
| sort `Time` desc
| limit 5000
```

## Tile 3: Logs for the failed traces

Logs whose trace_id matches a failed request from Tile 1 / Tile 2 (same lambdas, endpoints, status >= 400, last 3h).

```
// Tile 3: Logs for the failed traces (last 3h) - logs whose trace_id matches a failed request in Tile 1 / Tile 2
// A failed request with no row here = no log in Dynatrace for that trace (ERROR-only layer, or logger writes no trace_id)
data
  record(lambda="epc40n1-cc1-prd-DC-AcctFundsTransferInstr-TransferFunds in ca-central-1", endpoint="/prd-DC-AccountFundsTransferInstruction/ent-secure/payment-initiation/account-funds-transfer-instruction"),
  record(lambda="epc40n1-cc1-prd-DC-FXRateCanadianRetail-GetFXRateInfo in ca-central-1", endpoint="/prd-DC-FXRateCanadianRetail/currency-exchange/foreign-exchange-rate/ca-retail/get"),
  record(lambda="DC-CardEvaluation-CDK-cellacct-Lambda-prd-epc40n1-cc1 in ca-central-1", endpoint="/prd-DC-CardEvaluation-CDK-cellacct/ent-secure/guideline-compliance/payment-card/card-evaluation/get"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-ArgmtPtyLambda in ca-central-1", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-products-and-services/party/arrangement-relationship-view/get"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-ArgmtRelLambda in ca-central-1", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-product-and-service-directories/parties/arrangement-relationship-view/get"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-PartiesAgtLmbd in ca-central-1", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-products-and-services/arrangement/party-relationship-view/get"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-PtyArgmtLambda in ca-central-1", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-products-and-services/arrangement/arrangement-relationship-view/get"),
  record(lambda="DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountriesByGroup in ca-central-1", endpoint="/prd-DC-CountryInquiry-cellAcct/public-reference-data-management/country-groups/"),
  record(lambda="DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountries in ca-central-1", endpoint="/prd-DC-CountryInquiry-cellAcct/public-reference-data-management/countries"),
  record(lambda="DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountryByISOCode in ca-central-1", endpoint="/prd-DC-CountryInquiry-cellAcct/public-reference-data-management/countries/"),
  record(lambda="DC-CrossBorderRemittanceInstruction-Lambda-prd-epc40n1-cc1 in ca-central-1", endpoint="/prd-DC-CrossBorderRemittanceInstruction/payment-initiation/cross-border-account-funds-transfer-instruction"),
  record(lambda="DC-CustProcedure-CDK-cellAcct-CustProcLambda-prd-epc40n1-cc1 in ca-central-1", endpoint="/ent-secure/contact-dialogue/interaction-point-procedures/get"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-AddInst in ca-central-1", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instruction"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-GetInst in ca-central-1", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-GetAllInst in ca-central-1", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/get"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-UpdateInst in ca-central-1", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-DeleteInst in ca-central-1", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/delete"),
  record(lambda="DC-SI-Reporting-prd-epc40n1-GetTransactions in ca-central-1", endpoint="/prd-DC-SI-Reporting/standing-order/scheduled-instruction/transactions/get"),
  record(lambda="DC-SI-Reporting-prd-epc40n1-GetChangeHistory in ca-central-1", endpoint="/prd-DC-SI-Reporting/standing-order/scheduled-instruction/change-history/get")
| join [
    fetch spans, from: now() - 3h
    | filter span.kind == "server" and contains(faas.name, "epc40n1")
    | filter toLong(http.response.status_code) >= 400
    | fields lambda = concat(faas.name, " in ca-central-1"),
        ep = coalesce(request_attribute.Lambda_URI, `request_attribute.ReqAttr.Lambda_URI`, url.path, url.full),
        code = toLong(http.response.status_code),
        tid = toString(trace.id),
        sid = toString(dt.entity.service)
  ], kind:inner, on:{lambda}
| filter contains(right.ep, endpoint, caseSensitive:false)
| fields tid = right.tid, code = right.code, sid = right.sid
| dedup tid
| join [
    fetch logs, from: now() - 3h
    | filter contains(faas.name, "epc40n1")
    | filter isNotNull(trace_id)
    | fields tid = toString(trace_id), timestamp, lambda = faas.name, loglevel, content
  ], kind:inner, on:{tid}
| fields
    `Time` = right.timestamp,
    `Lambda` = right.lambda,
    `Status` = code,
    `Log level` = right.loglevel,
    `Log` = right.content,
    `Trace ID` = tid,
    `Trace link` = concat("https://<your-env>.apps.dynatrace.com/ui/apps/dynatrace.classic.services/#trace;gtf=-3h;gf=all;traceId=", tid, ";serviceId=", sid)
| sort `Time` desc
| limit 1000
```

## Known gaps
- The lambda layer ships ERROR logs only (DT_LOG_COLLECTION_FILTER_MIN_LEVEL=ERROR). Most 4xx are logged below ERROR, so many failed traces have no log in Tile 3.
- trace_id is on a log only if the lambda logger uses the OTel format (optional step in DT-125). Lambdas without it never appear in Tile 3. "View logs for this trace" on the trace page has the same limit.
- Dec 3: some 5xx spans had no log at all (timeouts and gateway errors log nothing). Full logs are only in CloudWatch.
- The span field for the endpoint is not verified. Your trace page shows the request attribute ReqAttr.Lambda_URI, so the query tries request_attribute.Lambda_URI, then request_attribute.ReqAttr.Lambda_URI, then url.path / url.full. If Tile 1 shows N/A everywhere, check that field name first.
- Counts (metric) and trace IDs (spans) come from different sources, so small differences are normal.
