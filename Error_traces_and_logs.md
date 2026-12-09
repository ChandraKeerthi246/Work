# HTTP error table with trace links + logs for those traces (Dec 9, 2026, v3)

Scope: the 19 lambdas of the "Http status code split per Lambda - Ent-Secure" table (UC1, UC2, UC4), AccArrRpt excluded.
Spans are kept 10 days. Cost = timeframe (7 days was ~466 GiB), so keep it short: 24h below. Both tables must use the same timeframe.
Replace <your-env> with your Dynatrace environment id (the part before .apps.dynatrace.com in your browser address bar).

## Table 1: HTTP errors with trace ID and trace link

```
// HTTP errors (status >= 400) per lambda, one row per failed request, with trace link
// UC1/UC2/UC4 lambdas, AccArrRpt excluded; same endpoint match as the Http status code split table
data
  record(lambda="epc40n1-cc1-prd-DC-AcctFundsTransferInstr-TransferFunds", endpoint="/prd-DC-AccountFundsTransferInstruction/ent-secure/payment-initiation/account-funds-transfer-instruction"),
  record(lambda="epc40n1-cc1-prd-DC-FXRateCanadianRetail-GetFXRateInfo", endpoint="/prd-DC-FXRateCanadianRetail/currency-exchange/foreign-exchange-rate/ca-retail/get"),
  record(lambda="DC-CardEvaluation-CDK-cellacct-Lambda-prd-epc40n1-cc1", endpoint="/prd-DC-CardEvaluation-CDK-cellacct/ent-secure/guideline-compliance/payment-card/card-evaluation/get"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-ArgmtPtyLambda", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-products-and-services/party/arrangement-relationship-view/get"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-ArgmtRelLambda", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-product-and-service-directories/parties/arrangement-relationship-view/get"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-PartiesAgtLmbd", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-products-and-services/arrangement/party-relationship-view/get"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-PtyArgmtLambda", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-products-and-services/arrangement/arrangement-relationship-view/get"),
  record(lambda="DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountriesByGroup", endpoint="/prd-DC-CountryInquiry-cellAcct/public-reference-data-management/country-groups/"),
  record(lambda="DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountries", endpoint="/prd-DC-CountryInquiry-cellAcct/public-reference-data-management/countries"),
  record(lambda="DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountryByISOCode", endpoint="/prd-DC-CountryInquiry-cellAcct/public-reference-data-management/countries/"),
  record(lambda="DC-CrossBorderRemittanceInstruction-Lambda-prd-epc40n1-cc1", endpoint="/prd-DC-CrossBorderRemittanceInstruction/payment-initiation/cross-border-account-funds-transfer-instruction"),
  record(lambda="DC-CustProcedure-CDK-cellAcct-CustProcLambda-prd-epc40n1-cc1", endpoint="/ent-secure/contact-dialogue/interaction-point-procedures/get"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-AddInst", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instruction"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-GetInst", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-GetAllInst", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/get"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-UpdateInst", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-DeleteInst", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/delete"),
  record(lambda="DC-SI-Reporting-prd-epc40n1-GetTransactions", endpoint="/prd-DC-SI-Reporting/standing-order/scheduled-instruction/transactions/get"),
  record(lambda="DC-SI-Reporting-prd-epc40n1-GetChangeHistory", endpoint="/prd-DC-SI-Reporting/standing-order/scheduled-instruction/change-history/get")
| join [
    fetch spans, from: now() - 24h
    | filter span.kind == "server"
    | filter in(faas.name, array("epc40n1-cc1-prd-DC-AcctFundsTransferInstr-TransferFunds", "epc40n1-cc1-prd-DC-FXRateCanadianRetail-GetFXRateInfo", "DC-CardEvaluation-CDK-cellacct-Lambda-prd-epc40n1-cc1", "DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-ArgmtPtyLambda", "DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-ArgmtRelLambda", "DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-PartiesAgtLmbd", "DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-PtyArgmtLambda", "DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountriesByGroup", "DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountries", "DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountryByISOCode", "DC-CrossBorderRemittanceInstruction-Lambda-prd-epc40n1-cc1", "DC-CustProcedure-CDK-cellAcct-CustProcLambda-prd-epc40n1-cc1", "DC-ScheduledInstruction-MA-prd-epc40n1-AddInst", "DC-ScheduledInstruction-MA-prd-epc40n1-GetInst", "DC-ScheduledInstruction-MA-prd-epc40n1-GetAllInst", "DC-ScheduledInstruction-MA-prd-epc40n1-UpdateInst", "DC-ScheduledInstruction-MA-prd-epc40n1-DeleteInst", "DC-SI-Reporting-prd-epc40n1-GetTransactions", "DC-SI-Reporting-prd-epc40n1-GetChangeHistory"))
    | filter toLong(http.response.status_code) >= 400
    | fields timestamp, lambda = faas.name, code = toLong(http.response.status_code),
        ep = coalesce(request_attribute.Lambda_URI, url.path, url.full),
        tid = toString(trace.id), duration
  ], kind:inner, on:{lambda}
| filter contains(right.ep, endpoint, caseSensitive:false)
| fields
    `Time` = right.timestamp,
    `Lambda` = lambda,
    `Status` = right.code,
    `Endpoint` = right.ep,
    `Duration (ms)` = round(toLong(right.duration) / 1000000.0, decimals:1),
    `Trace ID` = right.tid,
    `Trace link` = concat("https://<your-env>.apps.dynatrace.com/ui/apps/dynatrace.distributedtracing/explorer?traceId=", right.tid)
| sort `Time` desc
| limit 1000
```

## Table 2: Logs for those trace IDs

```
// Logs whose trace_id matches a failed request in Table 1 (same lambdas, endpoints, status >= 400, timeframe)
// A failed request with no row here = no log in Dynatrace for that trace (see gaps)
data
  record(lambda="epc40n1-cc1-prd-DC-AcctFundsTransferInstr-TransferFunds", endpoint="/prd-DC-AccountFundsTransferInstruction/ent-secure/payment-initiation/account-funds-transfer-instruction"),
  record(lambda="epc40n1-cc1-prd-DC-FXRateCanadianRetail-GetFXRateInfo", endpoint="/prd-DC-FXRateCanadianRetail/currency-exchange/foreign-exchange-rate/ca-retail/get"),
  record(lambda="DC-CardEvaluation-CDK-cellacct-Lambda-prd-epc40n1-cc1", endpoint="/prd-DC-CardEvaluation-CDK-cellacct/ent-secure/guideline-compliance/payment-card/card-evaluation/get"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-ArgmtPtyLambda", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-products-and-services/party/arrangement-relationship-view/get"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-ArgmtRelLambda", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-product-and-service-directories/parties/arrangement-relationship-view/get"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-PartiesAgtLmbd", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-products-and-services/arrangement/party-relationship-view/get"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-PtyArgmtLambda", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-products-and-services/arrangement/arrangement-relationship-view/get"),
  record(lambda="DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountriesByGroup", endpoint="/prd-DC-CountryInquiry-cellAcct/public-reference-data-management/country-groups/"),
  record(lambda="DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountries", endpoint="/prd-DC-CountryInquiry-cellAcct/public-reference-data-management/countries"),
  record(lambda="DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountryByISOCode", endpoint="/prd-DC-CountryInquiry-cellAcct/public-reference-data-management/countries/"),
  record(lambda="DC-CrossBorderRemittanceInstruction-Lambda-prd-epc40n1-cc1", endpoint="/prd-DC-CrossBorderRemittanceInstruction/payment-initiation/cross-border-account-funds-transfer-instruction"),
  record(lambda="DC-CustProcedure-CDK-cellAcct-CustProcLambda-prd-epc40n1-cc1", endpoint="/ent-secure/contact-dialogue/interaction-point-procedures/get"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-AddInst", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instruction"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-GetInst", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-GetAllInst", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/get"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-UpdateInst", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-DeleteInst", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/delete"),
  record(lambda="DC-SI-Reporting-prd-epc40n1-GetTransactions", endpoint="/prd-DC-SI-Reporting/standing-order/scheduled-instruction/transactions/get"),
  record(lambda="DC-SI-Reporting-prd-epc40n1-GetChangeHistory", endpoint="/prd-DC-SI-Reporting/standing-order/scheduled-instruction/change-history/get")
| join [
    fetch spans, from: now() - 24h
    | filter span.kind == "server"
    | filter in(faas.name, array("epc40n1-cc1-prd-DC-AcctFundsTransferInstr-TransferFunds", "epc40n1-cc1-prd-DC-FXRateCanadianRetail-GetFXRateInfo", "DC-CardEvaluation-CDK-cellacct-Lambda-prd-epc40n1-cc1", "DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-ArgmtPtyLambda", "DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-ArgmtRelLambda", "DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-PartiesAgtLmbd", "DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-PtyArgmtLambda", "DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountriesByGroup", "DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountries", "DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountryByISOCode", "DC-CrossBorderRemittanceInstruction-Lambda-prd-epc40n1-cc1", "DC-CustProcedure-CDK-cellAcct-CustProcLambda-prd-epc40n1-cc1", "DC-ScheduledInstruction-MA-prd-epc40n1-AddInst", "DC-ScheduledInstruction-MA-prd-epc40n1-GetInst", "DC-ScheduledInstruction-MA-prd-epc40n1-GetAllInst", "DC-ScheduledInstruction-MA-prd-epc40n1-UpdateInst", "DC-ScheduledInstruction-MA-prd-epc40n1-DeleteInst", "DC-SI-Reporting-prd-epc40n1-GetTransactions", "DC-SI-Reporting-prd-epc40n1-GetChangeHistory"))
    | filter toLong(http.response.status_code) >= 400
    | fields timestamp, lambda = faas.name, code = toLong(http.response.status_code),
        ep = coalesce(request_attribute.Lambda_URI, url.path, url.full),
        tid = toString(trace.id), duration
  ], kind:inner, on:{lambda}
| filter contains(right.ep, endpoint, caseSensitive:false)
| fields tid = right.tid, `Status` = right.code
| dedup tid
| join [
    fetch logs, from: now() - 24h
    | filter in(faas.name, array("epc40n1-cc1-prd-DC-AcctFundsTransferInstr-TransferFunds", "epc40n1-cc1-prd-DC-FXRateCanadianRetail-GetFXRateInfo", "DC-CardEvaluation-CDK-cellacct-Lambda-prd-epc40n1-cc1", "DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-ArgmtPtyLambda", "DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-ArgmtRelLambda", "DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-PartiesAgtLmbd", "DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-PtyArgmtLambda", "DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountriesByGroup", "DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountries", "DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountryByISOCode", "DC-CrossBorderRemittanceInstruction-Lambda-prd-epc40n1-cc1", "DC-CustProcedure-CDK-cellAcct-CustProcLambda-prd-epc40n1-cc1", "DC-ScheduledInstruction-MA-prd-epc40n1-AddInst", "DC-ScheduledInstruction-MA-prd-epc40n1-GetInst", "DC-ScheduledInstruction-MA-prd-epc40n1-GetAllInst", "DC-ScheduledInstruction-MA-prd-epc40n1-UpdateInst", "DC-ScheduledInstruction-MA-prd-epc40n1-DeleteInst", "DC-SI-Reporting-prd-epc40n1-GetTransactions", "DC-SI-Reporting-prd-epc40n1-GetChangeHistory"))
    | filter isNotNull(trace_id)
    | fields tid = toString(trace_id), timestamp, lambda = faas.name, loglevel, content
  ], kind:inner, on:{tid}
| fields
    `Time` = right.timestamp,
    `Lambda` = right.lambda,
    `Status` = `Status`,
    `Trace ID` = tid,
    `Log level` = right.loglevel,
    `Log` = right.content
| sort `Time` desc
| limit 1000
```

## Known gaps
- Layer setting DT_LOG_COLLECTION_FILTER_MIN_LEVEL=ERROR: only ERROR logs reach Dynatrace. Most 4xx are logged below ERROR, so many failed requests will have no log in Table 2.
- trace_id is on logs only if the lambda logger uses the OTel format (optional step in DT-125). A lambda without it never appears in Table 2.
- Dec 3: some 5xx spans had no log at all (timeouts and gateway errors log nothing). Full logs are only in CloudWatch.
- Trace link format is not verified: open one trace in Distributed Tracing and compare the address bar. Whether the dashboard table makes the URL clickable is also not verified.
- Unverified field names on spans: faas.name, request_attribute.Lambda_URI. If Table 1 returns nothing, check them first.
