---
title: A cheap CPU reranker for document search
date: '2026-11-28'
links:
- name: X thread, 3 posts
  url: https://x.com/search_cont/status/2126757610665750559
---

A thread on a team that distilled a 1B reranker into a 118M model that runs on CPU, for about $9 and an hour of training on one rented GPU. A hosted model wrote 73,329 questions from documents outside the test set, with no human labels, and the big reranker scored the candidates for the small one to learn from. On FinanceBench, answer pages in the top 5 went from 39 to 65 of 150. The cost is speed, at 3.0 seconds per search on 8 server cores.
