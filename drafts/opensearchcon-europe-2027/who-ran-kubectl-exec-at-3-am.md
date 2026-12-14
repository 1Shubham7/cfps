---
title: "Who Ran kubectl exec at 3 AM? Answering It With OpenSearch Security Analytics"
outcome: draft
conferences: [OpenSearchCon Europe 2027]
format: Presentation (40 min including Q&A)
field: engineering
speaker: I
---

Draft, not submitted. Sessionize form: https://sessionize.com/opensearchcon-europe-2027/ (closes 4 January 2027, 23:59 CET). Topic: Analytics + Security + Observability. Audience level: Intermediate. Presented before: No. Description limit is 1,200 characters. The Benefits field on the form is a single line, so it goes in as one paragraph.

## Description

Someone ran kubectl exec into a production pod at 3 AM. Three days later somebody asks who it was - and nobody can answer. Kubernetes records every request to the API server in its audit log, but most teams either never turn it on, or ship it somewhere nobody reads it.

OpenSearch Security Analytics looks like the answer. It ships with thousands of Sigma detection rules. But they are written for Windows, Linux, cloud trails and network devices. There is no log type for Kubernetes audit logs, so out of the box not a single rule is looking at your cluster.

In this talk, I will show how to build that missing piece. We will take the audit log from the API server into OpenSearch with Fluent Bit, define a custom log type and field mappings in Security Analytics, and write Sigma rules for the events you actually care about: exec into a pod, reading a secret, a new cluster-admin binding. By the end, "who ran kubectl exec at 3 AM?" is a finding with a name on it within a minute, and you will have the log type and rules to take home.

## Benefits to the Ecosystem

Kubernetes is where a large part of the OpenSearch community runs its workloads, and often OpenSearch itself, but Security Analytics has no log type for it. Teams who want detections on their cluster either give up or build the mappings from scratch, each one on their own. Audit logging has the same problem on the Kubernetes side: it is off by default, and a setup that records nothing useful looks exactly like a good one until the day of an investigation.

In this talk I want to hand over the piece that connects the two: a custom log type for Kubernetes audit events, the field mappings, and a small set of Sigma rules that answer real questions an on-call engineer gets asked. I will keep it to one question and answer it end to end, so attendees can repeat it on their own cluster and add their own rules. Everything shown is upstream Kubernetes, Fluent Bit and OpenSearch, and the log type and rules will be published as open source.

## Benefits to the Ecosystem (as filled, form limit 500 characters)

Kubernetes is where much of the OpenSearch community runs its workloads, but Security Analytics has no log type for it. Teams who want detections on their cluster either give up or build the mappings from scratch, each on their own. I want to hand over the missing piece: a custom log type for Kubernetes audit events, the field mappings, and Sigma rules that answer real on-call questions. All of it is upstream Kubernetes, Fluent Bit and OpenSearch, and will be published as open source.

## Additional Resources (form limit 500 characters)

https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/ | https://docs.opensearch.org/latest/security-analytics/ | https://docs.fluentbit.io/manual/pipeline/outputs/opensearch | https://github.com/SigmaHQ/sigma
