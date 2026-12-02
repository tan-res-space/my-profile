---
title: Fine-tuning made the model forget old skills
date: '2026-11-29'
links:
- name: X thread, 3 posts
  url: https://x.com/search_cont/status/2127107254172160079
- name: LinkedIn post
  url: https://www.linkedin.com/feed/update/urn:li:activity:7532875291417960449/
---

A paper from TTIC and Apple tuned Qwen2.5-7B for tool use in two ways. The two runs ended about 1 point apart on the task, but the run with the lower learning rate and smaller batch kept 9.27 points more of the old skills, and the post says the same held on Qwen2.5-14B. The takeaway is to run a few quick old tests, such as instruction following and code, before choosing a run.
