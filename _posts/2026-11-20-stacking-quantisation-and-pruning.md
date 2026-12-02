---
title: 'Stacking quantisation and pruning: what works'
date: '2026-11-20'
links:
- name: X thread, 3 posts
  url: https://x.com/search_cont/status/2123782205193277809
---

A thread on a study of 72 compression setups on four small models, 2.7B to 7B parameters. INT8 alone cut memory by 40 to 45% with under 0.5% accuracy loss, while NF4 plus L1 magnitude pruning collapsed in all 16 tested combinations. On CPU with llama.cpp, 4-bit ran 46 to 54% faster than 8-bit for under 0.5 perplexity points. The post says unstructured pruning should not be expected to save memory or time in dense storage.
