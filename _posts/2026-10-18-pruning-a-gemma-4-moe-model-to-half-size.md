---
title: Pruning a Gemma 4 mixture-of-experts model to half its size
date: '2026-10-18'
links:
- name: LinkedIn post, 18 Oct 2026
  url: https://www.linkedin.com/feed/update/urn:li:activity:7517602851737600000/
- name: X thread, 2 posts, 19 Nov 2026
  url: https://x.com/search_cont/status/2123410874970804667
---

The LinkedIn post says a fine-tuned Gemma 4 MoE was pruned from 48 GB to 24 GB by keeping the experts the router actually uses, and that how far fine-tuning moved the weights told little about which to keep. The X thread (19 Nov 2026) explains the idea: Gemma 4 26B-A4B has 128 experts per layer and uses 8 at a time, so removing 72 brings it to 24 GB, which fits one 40 GB A100. Keeping the most-used experts (REAP) changed answers in 2.2% of 469 tests, against 7.0% for random and 23.3% for weight size, with accuracy down 0.7 points.
