# Mistral AI: Microsoft Sentinel, Google SecOps and Elastic

The same data source as the Splunk add-on of this repository, for three other platforms.

| Platform | What is here |
|---|---|
| Microsoft Sentinel | `sentinel/Solutions/Mistral AI Audit`: CCF connector, 1 parser(s), 2 analytic rules, 1 hunting query |
| Google SecOps | `google-secops/mistral_ai`: response integration (Ping, Search Audit Logs) |
| Elastic | [`mistral_ai`](https://github.com/zmour/integrations/tree/add-mistral_ai-integration/packages/mistral_ai) |

**Not tested on a real Mistral AI account, Sentinel workspace or SecOps instance yet.** The checks below ran offline.

## What became of the Splunk add-on

| Splunk | Microsoft Sentinel |
|---|---|
| Input and source type `mistral:audit` | Table `MistralAI_Audit_CL`, filled by the CCF connector |
| CIM mapping (none) | Parsers `MistralAIAuditEvent`, with ASIM-style field names |
| Encrypted account | Secure parameters of the connector |
| Proxy, log level | Dropped: the collection runs in Azure |
| Position in the KV store | Dropped: Sentinel keeps the time window |

Detections are new, the add-on had none:

- **API key created** (Low): A new API key or admin API key was created. Check that the owner and the workspace are expected.
- **Mass deletion** (High): One actor deleted at least 10 objects in one hour: datasets, agents, libraries, keys or members.

## Checks

| Check | Result |
|---|---|
| Azure-Sentinel local validation (39 checks or more) | no failure; the .NET tests were skipped, no .NET here |
| KQL of the transforms, parsers, rules and hunting queries, with the Kusto language service | no error |
| ARM-TTK, run by the V3.1 packager | 50 passed, 0 failed |
| Google `mp validate` | 23 of 23 |
| Google `mp test`, with a simulated API (429, paging, wrong credentials) | all passed |
| Elastic package: pipelines, CEL program against a simulated API, package-spec | all passed; `elastic-package test` not run |

The packager looks up the Microsoft catalogue, which was not reachable. A new solution has no entry there, so the lookup was answered with an empty list.

## Limits

- The Admin API is in beta and has no paging cursor. The Sentinel connector reads 5-minute windows of at most 100 entries: more than 100 events in 5 minutes would be cut. The Google and Elastic ports read further pages by date.
- The Splunk add-on has no CIM mapping, so the ASIM-style fields are new.

## Send upstream

1. **Sentinel**: copy `sentinel/` over a fork of Azure/Azure-Sentinel, add `MistralAICCF` to `.script/tests/detectionTemplateSchemaValidation/ValidConnectorIds.json`, open the pull request. `publisherId` in `SolutionMetadata.json` must be the one of your Partner Center account.
2. **Google**: copy `google-secops/mistral_ai` to `content/response_integrations/third_party/community/` in a fork of chronicle/content-hub, sign the Google CLA, open the pull request.

Mistral AI is a trademark of its owner. These ports are not affiliated with or endorsed by Mistral AI, Microsoft, Google or Elastic.

Author: Ali Zemour (ali.zemour@gmail.com)
