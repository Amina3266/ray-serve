<h1 align="center">Ray Serve - Python Model Serving Framework for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0a65c2?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Ray Serve - model serving, deployment graphs, request batching, autoscaling replicas</i></p>

<p align="center"><img src="./assets/cover.png" alt="Ray Serve on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://amina3266.github.io/ray-serve/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend engineer at a mid-sized e-commerce company who has run Ray Serve in production for about two years. They own the recommendation and fraud scoring endpoints, roughly a dozen deployments behind an internal API gateway.

## Opening question
​
> Q: What does a normal day with Ray Serve actually look like for you?
​
Most mornings start with `serve status` to see which replicas scaled overnight. Then it is usually tuning a deployment: adjusting `num_replicas` or a batch config, redeploying with `serve run`, and watching latency in the dashboard. The actual model code changes far less often than the serving config around it.

## On the workflow

> Q: How do you start a new project in Ray Serve?

I begin with a single `@serve.deployment` class in one file and run it locally with `serve run app:deployment`. No cluster, no config file yet. Once the request path works, I split it into a graph with `Deployment.bind()` and only then think about replicas and resources. Starting simple saves a lot of rework.

> Q: What does the middle of a working session look like?

Lots of redeploys and watching. `serve run` in one terminal, `serve status` in another, and the Serve dashboard open for replica counts and latency. When something is slow I check whether request batching is kicking in and whether the bottleneck is the model or the queue in front of it.

> Q: How do you finish and hand something off?

I export the deployment graph as a config with `serve build`, commit it, and let the platform team apply it with `serve deploy`. The config file is the handoff artifact. If a rollout misbehaves, `serve deploy` on the previous config is the rollback, so I keep those files around.
​
## Hot takes

| Topic | Hot take |
| --- | --- |
| Autoscaling | best kept at defaults |
| Batching | worth learning early |
| Deployment graphs | overrated for small teams |
| Local dev | `serve run` beats everything |
| Replica count | tune after measuring, not before |

## Closing question

> Q: What would you tell someone starting with Ray Serve today?

Set `max_batch_size` and `batch_wait_timeout_ms` on day one, even if you leave batching off initially. Teams that add batching later usually discover their request handler was never written to accept lists, and retrofitting that through a deployment graph is a painful afternoon.

## Notes

Ray Serve is part of the Ray project, maintained by Anyscale and the open source community. Windows support for Ray has historically lagged Linux, so check the current release notes before relying on it in production.

<!-- m:6410ca4abc -->

