---
title: "Your OpenSearch Cluster Has an Expiry Date, and Nobody Wrote It Down"
outcome: draft
conferences: [OpenSearchCon Europe 2027]
format: Presentation (40 min including Q&A)
field: engineering
speaker: I
---

Draft, not submitted. Sessionize form: https://sessionize.com/opensearchcon-europe-2027/ (closes 4 January 2027, 23:59 CET). Topic: Operating OpenSearch. Audience level: Intermediate. Presented before: No. Description limit is 1,200 characters. The Benefits field on the form is a single line, so it goes in as one paragraph.

## Description

Every OpenSearch cluster on Kubernetes has a date on which it stops working, and most teams do not know theirs. The security plugin needs TLS between nodes and on the API, so on day one the operator generates the certificates for you and everything just works. Nobody writes down when they expire. When that day comes, nodes can no longer talk to each other, the security plugin does not initialize, and the cluster locks out everyone, including the admin who could fix it.

What makes it worse is that the obvious fix does not work. People delete the expired secrets, wait for new ones, and end up with a cluster stuck on "Security not initialized" with no clear way back.

In this talk, I will walk through how TLS in OpenSearch actually works: transport and HTTP certificates, the admin certificate, node DNs, and what the operator does and does not renew for you depending on its version. We will expire the certificates on a test cluster, watch it break and bring it back. Then we will set up rotation properly with cert-manager and hot reload, and an alert that fires long before the date arrives.

## Benefits to the Ecosystem

Certificate expiry is one of the few OpenSearch failures that comes with a date, and it still takes clusters down. The community forum has threads from people whose cluster never came back after a rotation, and most of them end without an answer. There is no feedback loop: a cluster whose certificates expire next month looks exactly like a healthy one until the day it is not.

The gap is not in the reference docs, it is in the operational side. Which certificate does what, what the operator renews and what it leaves to you, which versions reload a new certificate and which need a restart, and how to recover when the security plugin will not initialize. In this talk I want to hand over that model, a rotation drill attendees can run on their own cluster, and the alert that would have warned them. Everything shown is upstream OpenSearch, the OpenSearch Kubernetes Operator and cert-manager.

## Benefits to the Ecosystem (as filled, form limit 500 characters)

Certificate expiry is one of the few OpenSearch failures that comes with a date, and it still takes clusters down. The forum has threads from people whose cluster never came back after a rotation, and most end without an answer. I want to hand over what explains it: which certificate does what, what the operator renews and what it leaves to you, and how to recover when the security plugin will not initialize. Attendees leave with a rotation drill and an alert they can use on their own cluster.

## Additional Resources (form limit 500 characters)

https://docs.opensearch.org/latest/security/configuration/tls/ | https://github.com/opensearch-project/opensearch-k8s-operator/blob/main/docs/userguide/main.md | https://cert-manager.io/docs/ | https://forum.opensearch.org/t/cluster-stuck-in-security-not-initialized-loop-after-tls-certificate-rotation-2-11-1/27711 | https://github.com/Obmondo/KubeAid/tree/master/argocd-helm-charts/opensearch
