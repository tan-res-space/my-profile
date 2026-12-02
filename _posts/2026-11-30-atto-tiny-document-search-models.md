---
title: How small can a document search model get?
date: '2026-11-30'
links:
- name: X thread, 3 posts
  url: https://x.com/search_cont/status/2127416244085121088
- name: LinkedIn post
  url: https://www.linkedin.com/posts/tanmoy-roy-328b592b_how-small-can-a-document-search-model-get-share-7533182310771286016-PW3Y/
sources:
- name: Introducing Atto (Hugging Face blog)
  url: https://huggingface.co/blog/neuml/introducing-atto
---

A Hugging Face post on Atto tested tiny retrieval models, from 840 parameters up to 28 million. On three BEIR test sets, the 14M model averages 0.4892 nDCG@10, a little ahead of all-MiniLM-L6-v2 at 23M (0.4802). That is small enough for a plain CPU, but three small test sets is not a lot, so the post suggests running 20 or 30 real queries through both models before switching.
