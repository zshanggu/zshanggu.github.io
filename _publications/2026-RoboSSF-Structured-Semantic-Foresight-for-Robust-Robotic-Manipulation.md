---
title: "RoboSSF: Structured Semantic Foresight for Robust Robotic Manipulation"
collection: publications
category: conferences
permalink: /publication/2027-RoboSSF-Structured-Semantic-Foresight-for-Robust-Robotic-Manipulation
excerpt: 'Robotic manipulation'
date: 2026-12-02
venue: 'Association for the Advancement of Artificial Intelligence (AAAI)'
paperurl: 'https://openreview.net/forum?id=U3UbCXlMy3'
citation: 'Kuanning Wang, Ke Fan, Chenhao Qiu, Zeyu Shangguan, Yuqian Fu, Songen Gu, Yanwei Fu, Daniel Seita, Xiangyang Xue (2027). &quot;RoboSSF: Structured Semantic Foresight for Robust Robotic Manipulation.&quot; <i>AAAI</i>.'
---

Vision-language-action models provide strong semantic
grounding for robotic manipulation, but most policies do not
explicitly expose likely future scene evolution to the action
generator. Directly adding dense future features is not necessarily effective because the policy must integrate a large,
heterogeneous conditioning stream. We introduce RoboSSF,
a structured foresight-to-action interface. RoboSSF forecasts
consecutive future states in a semantic feature space, consolidates dense patch tokens through multi-granularity grouping
and merging, and lets action queries retrieve the resulting future information through an additional residual branch. This
design avoids future RGB reconstruction while preserving the
pretrained VLA conditioning path. Experiments across simulation benchmarks and real-world tasks show that RoboSSF
consistently improves manipulation success and robustness
over strong VLA baselines. Controlled ablations further show
that semantic forecasting and multi-granularity grouping provide complementary benefits under matched token counts.
