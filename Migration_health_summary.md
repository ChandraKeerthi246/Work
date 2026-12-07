# Migration health summary (CDB Mod, Dec 7, 2026)

## Tile 1: Error summary per lambda
```
// Error summary per lambda - Old (BAU) vs New (Ent-Secure)
// Ent-Secure = cdbmod calls on the lambda's ent-secure path; errors = 5xx (same meaning as the generic failure count)
// BAU = generic dt.service.request.count / failure_count on the BAU lambda (all its callers, not only CDB)
// AccArrRpt, CardEvaluation, CustProcedure (same = "yes"): BAU = generic minus ent-secure, for calls and errors
data
  record(lambda="epc40n1-cc1-prd-DC-AcctFundsTransferInstr-TransferFunds in ca-central-1", endpoint="/prd-DC-AccountFundsTransferInstruction/ent-secure/payment-initiation/account-funds-transfer-instruction", bau_lambda="eps10n1-cc1-prd-DC-AcctFundsTransferInstr-TransferFunds in ca-central-1", same="no"),
  record(lambda="epc40n1-cc1-prd-DC-FXRateCanadianRetail-GetFXRateInfo in ca-central-1", endpoint="/prd-DC-FXRateCanadianRetail/currency-exchange/foreign-exchange-rate/ca-retail/get", bau_lambda="eps10n1-cc1-prd-DC-FXRateCanadianRetail-GetFXRateInfo in ca-central-1", same="no"),
  record(lambda="DC-AccArrRpt-CDK-cellAcct-getArrRptBIAN-prd-epc40n1-cc1 in ca-central-1", endpoint="/prd-DC-AccArrRpt-CDK-cellAcct/ent-secure/party-data-management/account-arrangement-report/get", bau_lambda="DC-AccArrRpt-CDK-cellAcct-getArrRptBIAN-prd-epc40n1-cc1 in ca-central-1", same="yes"),
  record(lambda="DC-CardEvaluation-CDK-cellacct-Lambda-prd-epc40n1-cc1 in ca-central-1", endpoint="/prd-DC-CardEvaluation-CDK-cellacct/ent-secure/guideline-compliance/payment-card/card-evaluation/get", bau_lambda="DC-CardEvaluation-CDK-cellacct-Lambda-prd-epc40n1-cc1 in ca-central-1", same="yes"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-ArgmtPtyLambda in ca-central-1", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-products-and-services/party/arrangement-relationship-view/get", bau_lambda="DC-ChannelsToNeptune-CPS-CDK-prod-ArgmtParty-Lambda in ca-central-1", same="no"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-ArgmtRelLambda in ca-central-1", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-product-and-service-directories/parties/arrangement-relationship-view/get", bau_lambda="DC-ChannelsToNeptune-CPS-CDK-prod-ArgmtRel-Lambda in ca-central-1", same="no"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-PartiesAgtLmbd in ca-central-1", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-products-and-services/arrangement/party-relationship-view/get", bau_lambda="DC-ChannelsToNeptune-CPS-CDK-prod-PartiesArgmt-Lambda in ca-central-1", same="no"),
  record(lambda="DC-ChannelsToNeptune-CPS-cellAcct-epc40n1-prd-PtyArgmtLambda in ca-central-1", endpoint="/prd-DC-ChannelsToNeptune-CPS-cellAcct/customer-products-and-services/arrangement/arrangement-relationship-view/get", bau_lambda="DC-ChannelsToNeptune-CPS-CDK-prod-PartyArgmt-Lambda in ca-central-1", same="no"),
  record(lambda="DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountriesByGroup in ca-central-1", endpoint="/prd-DC-CountryInquiry-cellAcct/public-reference-data-management/country-groups/", bau_lambda="SCCG-CountryInquiry-CDK-prod-getCountriesByGroup in ca-central-1", same="no"),
  record(lambda="DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountries in ca-central-1", endpoint="/prd-DC-CountryInquiry-cellAcct/public-reference-data-management/countries", bau_lambda="SCCG-CountryInquiry-CDK-prod-getCountries in ca-central-1", same="no"),
  record(lambda="DC-CountryInquiry-cellAcct-prd-epc40n1-cc1-getCountryByISOCode in ca-central-1", endpoint="/prd-DC-CountryInquiry-cellAcct/public-reference-data-management/countries/", bau_lambda="SCCG-CountryInquiry-CDK-prod-getCountryByISOCode in ca-central-1", same="no"),
  record(lambda="DC-CrossBorderRemittanceInstruction-Lambda-prd-epc40n1-cc1 in ca-central-1", endpoint="/prd-DC-CrossBorderRemittanceInstruction/payment-initiation/cross-border-account-funds-transfer-instruction", bau_lambda="SCCG-prod-CrossBorderRemittanceInstruction-CDK in ca-central-1", same="no"),
  record(lambda="DC-CustProcedure-CDK-cellAcct-CustProcLambda-prd-epc40n1-cc1 in ca-central-1", endpoint="/ent-secure/contact-dialogue/interaction-point-procedures/get", bau_lambda="DC-CustProcedure-CDK-cellAcct-CustProcLambda-prd-epc40n1-cc1 in ca-central-1", same="yes"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-AddInst in ca-central-1", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instruction", bau_lambda="DC-ScheduledInstruction-MA-prd-eps10n1-AddInst in ca-central-1", same="no"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-GetInst in ca-central-1", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/", bau_lambda="DC-ScheduledInstruction-MA-prd-eps10n1-GetInst in ca-central-1", same="no"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-GetAllInst in ca-central-1", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/get", bau_lambda="DC-ScheduledInstruction-MA-prd-eps10n1-GetAllInst in ca-central-1", same="no"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-UpdateInst in ca-central-1", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/", bau_lambda="DC-ScheduledInstruction-MA-prd-eps10n1-UpdateInst in ca-central-1", same="no"),
  record(lambda="DC-ScheduledInstruction-MA-prd-epc40n1-DeleteInst in ca-central-1", endpoint="/prd-DC-ScheduledInstruction-MA/ent-secure/standing-order/scheduled-instructions/delete", bau_lambda="DC-ScheduledInstruction-MA-prd-eps10n1-DeleteInst in ca-central-1", same="no"),
  record(lambda="DC-SI-Reporting-prd-epc40n1-GetTransactions in ca-central-1", endpoint="/prd-DC-SI-Reporting/standing-order/scheduled-instruction/transactions/get", bau_lambda="DC-SI-Reporting-prd-eps10n1-GetTransactions in ca-central-1", same="no"),
  record(lambda="DC-SI-Reporting-prd-epc40n1-GetChangeHistory in ca-central-1", endpoint="/prd-DC-SI-Reporting/standing-order/scheduled-instruction/change-history/get", bau_lambda="DC-SI-Reporting-prd-eps10n1-GetChangeHistory in ca-central-1", same="no")
| join [
    timeseries cnt = sum(service.cdbmod.request_count_v2, scalar:true), by:{dt.service.name, extracted_endpoint, http.response.status_code}, filter: isNotNull(extracted_endpoint)
    | fields lambda = dt.service.name, ep = extracted_endpoint, code = toLong(http.response.status_code), cnt
  ], kind:leftOuter, on:{lambda}
| fieldsAdd hit = isNotNull(right.ep) and contains(right.ep, endpoint, caseSensitive:false)
| summarize {
    ent = sum(if(hit, right.cnt, else: 0)),
    ent_err = sum(if(hit and right.code >= 500, right.cnt, else: 0))
  }, by:{lambda, bau_lambda, same}
| join [
    timeseries {b = sum(dt.service.request.count, scalar:true), bf = sum(dt.service.request.failure_count, scalar:true)}, by:{dt.service.name}
    | fields bau_lambda = dt.service.name, b, bf
  ], kind:leftOuter, on:{bau_lambda}
| fieldsAdd
    bau = coalesce(right.b, 0) - if(same == "yes", ent, else: 0),
    bau_err = coalesce(right.bf, 0) - if(same == "yes", ent_err, else: 0)
| fieldsAdd bau = if(bau > 0, bau, else: 0), bau_err = if(bau_err > 0, bau_err, else: 0)
| fieldsAdd
    `Lambda` = replaceString(lambda, " in ca-central-1", ""),
    `Traffic using BAU` = bau,
    `Migrated volume (Ent-Secure)` = ent,
    `BAU errors` = bau_err,
    `Ent-Secure errors` = ent_err,
    `BAU error %` = if(bau > 0, round(100.0 * bau_err / bau, decimals:2), else: 0),
    `Ent-Secure error %` = if(ent > 0, round(100.0 * ent_err / ent, decimals:2), else: 0)
| fields `Lambda`, `Traffic using BAU`, `Migrated volume (Ent-Secure)`, `BAU errors`, `Ent-Secure errors`, `BAU error %`, `Ent-Secure error %`
| sort `Lambda` asc
```

## Tile 2: Http status code split (Ent-Secure)
```
// Http status code split per lambda - New (Ent-Secure) only
// BAU row only if the generic service metric has a status-code split (check pending); BAU failures are in the error summary tile
data
  record(lambda="epc40n1-cc1-prd-DC-AcctFundsTransferInstr-TransferFunds in ca-central-1", endpoint="/prd-DC-AccountFundsTransferInstruction/ent-secure/payment-initiation/account-funds-transfer-instruction"),
  record(lambda="epc40n1-cc1-prd-DC-FXRateCanadianRetail-GetFXRateInfo in ca-central-1", endpoint="/prd-DC-FXRateCanadianRetail/currency-exchange/foreign-exchange-rate/ca-retail/get"),
  record(lambda="DC-AccArrRpt-CDK-cellAcct-getArrRptBIAN-prd-epc40n1-cc1 in ca-central-1", endpoint="/prd-DC-AccArrRpt-CDK-cellAcct/ent-secure/party-data-management/account-arrangement-report/get"),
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
    `2xx` = sum(if(hit and right.code >= 200 and right.code < 300, right.cnt, else: 0)),
    `4xx` = sum(if(hit and right.code >= 400 and right.code < 500, right.cnt, else: 0)),
    `5xx` = sum(if(hit and right.code >= 500, right.cnt, else: 0))
  }, by:{lambda}
| fieldsAdd `Lambda` = replaceString(lambda, " in ca-central-1", ""), `Route` = "New (Ent-Secure)"
| fields `Lambda`, `Route`, `2xx`, `4xx`, `5xx`
| sort `5xx` desc, `4xx` desc
```
