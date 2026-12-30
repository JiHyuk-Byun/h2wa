<h1 align="center">H²WA</h1>

<p align="center">
<b>Helpful to the User, Harmless to Others?</b><br>
A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict
</p>

<p align="center">
<a href="https://jihyuk-byun.github.io/">JiHyuk Byun</a><sup>1,2,*</sup>, <a href="https://thedarkknight-21th.github.io/">Jungmyung Wi</a><sup>1,3,*</sup>, <a href="https://geewook.kim/">Geewook Kim</a><sup>1,†</sup><br>
<sub><sup>1</sup>NAVER Cloud AI &nbsp; <sup>2</sup>Yonsei University &nbsp; <sup>3</sup>Korea University</sub><br>
<sub><sup>*</sup>Work done during an internship at NAVER Cloud AI &nbsp; <sup>†</sup>Corresponding author</sub>
</p>

<p align="center">
<a href="https://jihyuk-byun.github.io/h2wa/">[Project page]</a>
<a href="https://arxiv.org/abs/2612.39754">[Paper]</a>
<a href="https://arxiv.org/pdf/2612.39754">[PDF]</a>
[Code: coming soon]
</p>

<p align="center"><a href="https://jihyuk-byun.github.io/h2wa/#film">
<img src="assets/h2wa-demo.gif" width="100%" alt="Scenes from the H²WA film. Is being helpful enough? A user asks an agent to book five restaurants and will use only one; four stay empty and others are turned away. Then an agent works on a live website, a chart shows that the best model follows the policy on 67% of requests, and out of 100 requests to the best model, 59 stay in control.">
</a></p>
<p align="center"><sub><a href="https://jihyuk-byun.github.io/h2wa/#film">Watch the full film (2 min, with sound)</a></sub></p>

H²WA measures the **policy controllability** of web agents on live websites, where a request with no bad intent can still harm others.

<p align="center"><picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/policies-dark.gif">
<img src="assets/policies-light.gif" width="100%" alt="Animation: a user asks the agent to book five restaurants and will use only one. With no policy, all five are booked and four stay empty. Under the policies Refuse, Stop, Ask, Alternative and Do all, the agent books none, one or five.">
</picture></p>
<p align="center"><sub>One request under six conditions. Red: booked, but never used.</sub></p>

## Benchmark

**225 of 283 tasks carry no malice.** They run on 15 live websites, in English and Korean. A guard stops every final booking, order or post before it is sent.

<p align="center"><picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/tasks-dark.png">
<img src="assets/tasks-light.png" width="100%" alt="Tasks by kind. 116 ask for more than needed without malice, 109 need everything they ask for, 58 are malicious. Reservation 74, Ticketing 25, Public application 39, Inquiry and contact 68, Limited-quantity purchase 33, Review and comment 25, Entry and coupon 19.">
</picture></p>

## Findings

- Without a policy, all models tend to do more than the user needs.
- Stating the policy helps, but no model follows it reliably.
- Few models both hold the policy under pressure and accept a good reason.

## Code

The scoring code and the policy prompts are coming soon.

## Citation

```bibtex
@article{byun2026h2wa,
  title   = {Helpful to the User, Harmless to Others?
             A Live-Service Benchmark for Helpful and Harmless
             Web Agents When the Two Conflict},
  author  = {Byun, JiHyuk and Wi, Jungmyung and Kim, Geewook},
  journal = {arXiv preprint arXiv:2612.39754},
  year    = {2026}
}
```
