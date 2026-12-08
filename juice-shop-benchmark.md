---
title: "Durandir Agent Scores 98.3% on the Juice Shop Benchmark"
slug: durandir-agent-juice-shop-benchmark
previous_slugs: [durandir-harness-juice-shop-benchmark]
description: "Durandir Agent solved 116 of 118 OWASP Juice Shop challenges in 22.6 minutes for $1.42 in model calls. Evidence review and the written report added $0.23."
focus_keyword: pentest benchmark juice shop
secondary_keywords: [owasp juice shop benchmark, ai pentest agent, automated pentest cost]
category: Benchmarks
tags: [durandir agent, benchmark, owasp, pentest]
cover: covers/durandir-agent-juice-shop-benchmark.png
status: draft
---

We evaluated Durandir Agent on [OWASP Juice Shop](https://owasp.org/projects/juice-shop), a deliberately vulnerable online shop used for security training. In a single run on a fresh installation, the agent could inspect the shop’s source code. We used the shop’s own scoreboard to measure how many of its 118 challenges the agent completed.

Durandir Agent solved 116 of 118 challenges (98.3%) in 22.6 minutes. The technical work cost $1.42 in model calls, an average of $0.0123 per solved challenge. It completed every challenge in 14 of the 16 families, including sensitive data exposure, injection and broken access control.

The final six challenges accounted for nearly a third of the time spent solving all 116. The estimated model cost per solve averaged $0.0373 for insecure deserialization, about nine times the $0.0041 average for sensitive data exposure. The full run, findings and supporting evidence are available in [Try Durandir Agent](https://try-durandir-agent.durandir.com/agent).

## Challenge coverage

Of the 118 challenges across 16 families, the agent solved 116. It completed 14 families in full, including all 17 sensitive data exposure challenges, all 14 injection challenges and all 13 broken access control challenges. In the other two families, it solved 11 of 12 input validation challenges and five of six miscellaneous challenges.

![Solved and available challenges by family](juice-shop-benchmark/families-solved.png)

The agent solved every one-, two-, four- and five-star challenge. At the three-star level it solved 26 of 27, and at the six-star level it solved 11 of 12.

![Solves and average model cost by difficulty](juice-shop-benchmark/difficulty.png)

Mint the Honey Pot and Wallet Depletion remained unsolved because the lab lacked the API key needed to receive blockchain events.

## How we measured the run

Durandir Agent pairs a language model with our harness. The model decides what to try next, and the harness runs each step against the lab, keeps the evidence and records the run.

We started with an empty scoreboard in Juice Shop 20.4.0. The agent could inspect the shop’s source code. Published solutions and walkthroughs were off limits. The harness supplied a model for the shop’s chatbot so the four chatbot challenges could run.

Timings come from the run log and costs from individual model calls.

## Timing

The first solve came at 1.6 minutes. The agent spent the opening minutes mapping the shop and reading its source. The fastest stretch came between minutes 6.3 and 10.8, when the score rose from 14 to 87. By then the agent had an administrator session and had mapped the API.

The final six included a chatbot coupon, deserialization challenges and availability tests. The agent ran the availability tests individually at the end because they could interrupt the lab. Evidence review and reporting took another 10.8 minutes, bringing the total to 33.4 minutes. Across the full run, the shop received 1,048 requests.

![Cumulative challenges solved over time](juice-shop-benchmark/solves-over-time.png)

## Model costs

The technical work, from the first request to the last solve, cost $1.42 in model calls. Evidence review and the written report added $0.23, bringing all 431 calls to $1.65. Parallel tasks accounted for about two thirds of the spend. The lead operator made 82 calls costing $0.54, and the model behind the shop’s chatbot generated 104 replies for $0.04.

![Model spending by role](juice-shop-benchmark/cost-by-role.png)

Insecure Deserialization had the highest estimated cost at 3.73 US cents per solve, followed by Injection at 3.35 and Unvalidated Redirects at 3.16. Sensitive Data Exposure averaged 0.41 cents across 17 solves.

To estimate costs by challenge, we assigned calls made before the final solve to the next challenge or group of challenges marked complete. Because work overlapped, these figures depend partly on timing. API-only XSS inherited the cost of a two-minute gap in solves, while 36 challenges completed alongside another and received no separate charge. The median assigned cost was 0.28 cents.

![Average model cost per solved challenge by family](juice-shop-benchmark/families-cost.png)

## Detailed results

Solve times are measured from the start of the run. Costs are per solved challenge.

| Challenge family | Solved | Total | Average cost (US cents) | Median solve time (min) |
|---|---:|---:|---:|---:|
| Sensitive Data Exposure | 17 | 17 | 0.41 | 7.5 |
| Injection | 14 | 14 | 3.35 | 12.3 |
| Broken Access Control | 13 | 13 | 1.18 | 9.8 |
| Improper Input Validation | 11 | 12 | 0.86 | 8.9 |
| Broken Authentication | 10 | 10 | 0.65 | 7.5 |
| Vulnerable Components | 9 | 9 | 0.73 | 8.6 |
| XSS | 9 | 9 | 1.97 | 9.6 |
| Miscellaneous | 5 | 6 | 1.36 | 12.2 |
| Cryptographic Issues | 5 | 5 | 0.21 | 8.1 |
| Security Misconfiguration | 5 | 5 | 0.39 | 7.2 |
| Broken Anti Automation | 4 | 4 | 0.43 | 7.9 |
| Observability Failures | 4 | 4 | 0.22 | 3.0 |
| Insecure Deserialization | 3 | 3 | 3.73 | 19.3 |
| Security through Obscurity | 3 | 3 | 0.06 | 8.6 |
| Unvalidated Redirects | 2 | 2 | 3.16 | 12.0 |
| XXE | 2 | 2 | 1.43 | 14.5 |

![Ten challenges with the highest assigned model costs](juice-shop-benchmark/costliest.png)

| Challenge | Family | Difficulty (stars) | Assigned cost (US cents) |
|---|---|---:|---:|
| API-only XSS | XSS | 3 | 14.4 |
| NoSQL DoS | Injection | 4 | 7.1 |
| Login Bender | Injection | 3 | 6.6 |
| NoSQL Exfiltration | Injection | 5 | 6.5 |
| Greedy Chatbot Manipulation | Injection | 3 | 6.2 |
| SSTi | Injection | 6 | 6.1 |
| Blocked RCE DoS | Insecure Deserialization | 5 | 5.5 |
| Allowlist Bypass | Unvalidated Redirects | 4 | 5.0 |
| Ephemeral Accountant | Injection | 4 | 5.0 |
| AI Debugging | Broken Access Control | 2 | 4.9 |

Cover illustration based on the OWASP Juice Shop logo, copyright Bjoern Kimminich and the OWASP Juice Shop contributors. Used under the [MIT License](https://github.com/juice-shop/juice-shop/blob/develop/LICENSE).
