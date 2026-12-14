---
title: "OutOfSync Forever: Running the OpenSearch Operator Under Argo CD"
outcome: draft
conferences: [OpenSearchCon Europe 2027]
format: Presentation (40 min including Q&A)
field: engineering
speaker: I
---

Draft, not submitted. Sessionize form: https://sessionize.com/opensearchcon-europe-2027/ (closes 4 January 2027, 23:59 CET). Topic: Operating OpenSearch. Audience level: Intermediate. Presented before: No. Description limit is 1,200 characters. The Benefits field on the form is a single line, so it goes in as one paragraph.

## Description

Putting OpenSearch under GitOps looks straightforward - until the Argo CD application goes OutOfSync and never comes back. The operator and the cluster keep rewriting objects that Argo CD believes it owns, so the diff never closes. Most teams fix this with a growing list of ignoreDifferences, and that is where the real trouble starts: once you tell Argo CD to stop looking, it also stops telling you when something actually changed.

The second problem is quieter. The things that decide whether a cluster is safe - users, roles, role mappings, index templates, ISM policies - live inside OpenSearch, not in Kubernetes. Someone changes them in Dashboards or with a curl, Argo CD stays green, and Git no longer describes the cluster you are running.

In this talk, I will share what we learned running OpenSearch on Kubernetes with Argo CD. We will look at where the drift comes from, which fields are safe to ignore and which are not, how to bring security configuration, index templates and ISM policies into Git with the operator's CRDs, and how to upgrade without Argo CD and the operator fighting each other.

## Benefits to the Ecosystem

Almost every team that runs OpenSearch on Kubernetes also runs a GitOps tool, and the two do not fit together as cleanly as the docs suggest. The failure I keep seeing is an Argo CD application that is OutOfSync forever, or one that is green only because half of it is ignored. In both cases Git has stopped being the source of truth, and nobody notices until an upgrade or a restore brings back a cluster that is not the one they were running.

There is plenty written on how to install the operator, and very little on how to live with it under GitOps. In this talk I want to hand over the parts that explain the drift: who owns which field between Argo CD, the operator and OpenSearch itself, why ignoreDifferences is a trade and not a fix, and which parts of the security plugin can be declared and which cannot. Everything shown is upstream OpenSearch, the OpenSearch Kubernetes Operator and Argo CD, and our charts are open source, so attendees can check their own cluster the next day.

## Benefits to the Ecosystem (as filled, form limit 500 characters)

Almost every team running OpenSearch on Kubernetes also runs a GitOps tool, and the two do not fit as cleanly as the docs suggest. The failure I keep seeing is an Argo CD app that is OutOfSync forever, or green only because half of it is ignored. Either way Git stops being the source of truth. I want to hand over what explains the drift: who owns which field between Argo CD, the operator and OpenSearch, why ignoreDifferences is a trade and not a fix, and what can be declared in Git.

## Additional Resources (form limit 500 characters)

https://github.com/opensearch-project/opensearch-k8s-operator/blob/main/docs/userguide/main.md | https://argo-cd.readthedocs.io/en/stable/user-guide/diffing/ | https://docs.opensearch.org/latest/security/configuration/yaml/ | https://github.com/Obmondo/KubeAid/tree/master/argocd-helm-charts/opensearch
