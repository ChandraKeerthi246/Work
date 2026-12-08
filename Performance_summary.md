# Performance summary (CDB Mod, Dec 8, 2026)

Same logic as the Migration Traffic Summary table: ent-secure = endpoint contains-match per lambda; BAU = generic metric on the BAU lambda; for the 3 same-lambda ones BAU = generic minus ent-secure. Not run yet.

Verdict: Change % > 10 = Increased (breach; set a threshold on Change % > 10 = red), < -10 = Decreased, else No change. N/A when one side has no traffic.

## Tile: Performance Summary - Old (BAU) vs New (Ent-Secure)
```
// Performance Summary - Old (BAU) vs New (Ent-Secure), per lambda
// Ent-Secure = cdbmod calls whose endpoint contains the lambda's ent-secure path
// BAU = generic dt.service.request.* on the BAU lambda (all its callers, not only CDB)
// same == "yes" (AccArrRpt, CardEvaluation, CustProcedure): BAU = generic minus ent-secure
// response time is in microseconds -> shown in ms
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
    timeseries {cnt = sum(service.cdbmod.request_count_v2, scalar:true), rt = avg(service.cdbmod.response_time, scalar:true)}, by:{dt.service.name, extracted_endpoint}, filter: isNotNull(extracted_endpoint)
    | fields lambda = dt.service.name, cnt, rt, ep = extracted_endpoint
  ], kind:leftOuter, on:{lambda}
| fieldsAdd hit_ent = isNotNull(right.ep) and contains(right.ep, endpoint, caseSensitive:false)
| summarize {
    ent    = sum(if(hit_ent, right.cnt, else: 0)),
    ent_rt = sum(if(hit_ent, right.rt * right.cnt, else: 0))
  }, by:{lambda, bau_lambda, same}
| join [
    timeseries {bcnt = sum(dt.service.request.count, scalar:true), brt = avg(dt.service.request.response_time, scalar:true)}, by:{dt.service.name}
    | fields bau_lambda = dt.service.name, bcnt, brt
  ], kind:leftOuter, on:{bau_lambda}
| fieldsAdd
    bau    = if(same == "yes", coalesce(right.bcnt, 0) - ent, else: coalesce(right.bcnt, 0)),
    bau_rt = if(same == "yes", coalesce(right.brt * right.bcnt, 0) - ent_rt, else: coalesce(right.brt * right.bcnt, 0))
| fieldsAdd bau = if(bau > 0, bau, else: 0)
| fieldsAdd total = bau + ent
| lookup [fetch dt.entity.service | fields id, entity.name], sourceField:lambda, lookupField:entity.name, prefix:"svc."
| fieldsAdd svcURL = concat("https://tno14693.apps.dynatrace.com/ui/apps/dynatrace.classic.services/ui/entity/", svc.id)
| fieldsAdd avgold = if(bau > 0, bau_rt / bau / 1000.0, else: 0.0),
            avgnew = if(ent > 0, ent_rt / ent / 1000.0, else: 0.0)
| fieldsAdd
    Lambda = if(isNull(svc.id), lambda, else: concat("[", lambda, "](", svcURL, ")")),
    Traffic = if(ent == 0, "Old path only", else: if(bau == 0, "New path only", else: "Split")),
    `Total Volume` = total,
    `Migrated Volume %` = if(total > 0, round(100.0 * ent / total, decimals: 2), else: 0.0),
    `BAU Traffic Response Time` = round(avgold, decimals: 2),
    `Ent-secure Traffic Response Time` = round(avgnew, decimals: 2),
    `Change %` = if(bau > 0 and ent > 0, round(100.0 * (avgnew - avgold) / avgold, decimals: 1), else: 0.0)
| fieldsAdd verdict = if(bau == 0 or ent == 0, "N/A",
                  else: if(`Change %` > 10, "Increased",
                  else: if(`Change %` < -10, "Decreased",
                  else: "No change (within 10%)")))
| fields Lambda, Traffic, `Total Volume`, `Migrated Volume %`, `BAU Traffic Response Time`, `Ent-secure Traffic Response Time`, `Change %`, verdict
| sort `Change %` desc
```

## Single tile: Lambdas slower on Ent-Secure (>10% avg)
Replace the last two lines (`| fields ...` and `| sort ...`) with:
```
| filter `Change %` > 10
| summarize `Lambdas slower on Ent-Secure` = count()
```
Threshold: value > 0 = red.
