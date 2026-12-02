---
title: Must every coding-agent task go to the big model?
date: '2026-11-26'
links:
- name: X thread, 3 posts
  url: https://x.com/search_cont/status/2125947097434243497
---

A thread on a paper from AMD and NTU that tests 36 open-weight models on SWE-bench Verified. A timeout cascade runs a 30B model first and hands the task to a 355B model if it does not finish in time. With a 120-minute limit, GPU-hours drop 16.4% on all tasks and 33.5% on easy tasks, with no drop in resolve rate. The post notes the authors simulate the cascade from one run per task.
