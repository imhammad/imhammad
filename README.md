<p align="center"><img alt="Hammad Hassan. A dark red dragon circles the name and breathes fire on it." src="assets/hero.svg" width="100%"></p>

<p align="center">
  I build AI systems that can show their work.<br>
  Final-year CS at Albukhary International University. <b>Looking for an AI Engineering internship.</b>
</p>

<p align="center">
  <a href="https://imhammad.github.io/Portfolio-Website/">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/hammad-has/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:hammadhassan319@gmail.com">hammadhassan319@gmail.com</a>
</p>

<br>

### [modelbump](https://github.com/imhammad/modelbump)

<img src="assets/card-modelbump.svg" alt="modelbump finds a retired model in the code, tests the replacement and opens a pull request" width="100%">

Every hosted LLM has an expiry date. When a provider retires one, apps either break or keep running on a replacement that quietly answers differently, and in the 40,876 migrations I studied, most projects only moved after the old model was already gone. **modelbump** catches the retirement in CI, tests the new model on your app's own prompts until any difference is statistically real, repairs the prompts that got worse, and opens the pull request with the evidence attached.

<!-- live:start -->
```text
next LLM shutdown, from modelbump's registry (updated daily)
gpt-5.1 · OpenAI · 1 Apr 2027 · 98 days left (+2 more that day)
```
<!-- live:end -->

`pip install modelbump` &nbsp;·&nbsp; v1.0 &nbsp;·&nbsp; GitHub Action &nbsp;·&nbsp; [docs](https://imhammad.github.io/modelbump/)

<br>

<table>
<tr>
<td width="50%" valign="top">

<img src="assets/card-airsight.svg" alt="A cheap sensor reading high on a humid night, the official monitor, and AirSight's correction tracking the monitor" width="100%">

**[AirSight](https://github.com/imhammad/airsight)**

The Bay Area has 12 official air monitors and over 2,600 cheap sensors that read wrong whenever it's humid. AirSight learns from the 39 spots where both sit side by side, corrects every sensor on the map and forecasts the next 24 hours. Then it publishes its own error, live. When December's air pushed that error up, it was retrained, and the new model only went live after beating the old one on two weeks neither had seen.

[![live error](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fairsight.tailbcc5c4.ts.net%2Fv1%2Faccuracy%3Fdays%3D7&query=%24.headline_mae.corrected&label=error%20this%20week&suffix=%20%C2%B5g%2Fm%C2%B3&color=1e5a85&cacheSeconds=3600)](https://airsight.tailbcc5c4.ts.net/accuracy)

</td>
<td width="50%" valign="top">

<img src="assets/card-engram.svg" alt="engram answering a question about the week from memories stored only on the Mac" width="100%">

**[engram](https://github.com/imhammad/engram)**

A memory for your Mac that never touches the internet. It notices what you actually spend time on, reads it on-device, encrypts it, and answers questions about your own week with a local model in under a second.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="assets/card-calib.svg" alt="As noise rises, a distilled model's confidence stays high while its accuracy falls" width="100%">

**[calib-compress](https://github.com/imhammad/calib-compress)** <sub>research</sub>

The AI on your phone is usually a shrunken model: pruned, quantized or distilled. I'm studying whether those smaller models still know when they're unsure once the real world stops looking like their training data. 33 models, 78 kinds of shifted data.

</td>
<td width="50%" valign="top">

<img src="assets/card-hummingbird.svg" alt="A rough prompt in a text box rewritten into a clear one by an overlay" width="100%">

**HummingBird** <sub>final year project</sub>

A Windows overlay that sits on top of whatever you're typing in and turns a rough AI prompt into a clear one before you hit send. No copying into another app. <sub>Code is private for now.</sub>

</td>
</tr>
</table>

<br>

**[Aletheia CS Club](https://aletheia-cs-club.vercel.app/)** · founder. A university CS club with one metric: does this get someone hired? Workshops, an Arduino for Girls series, and a [learning platform](https://aletheia-ashen.vercel.app/) for CS students.
