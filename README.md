[![Walk With Gowtham. A 3D tour of my banking infrastructure projects.](/banner.png)](https://gowtham-banking-lab.quirkypeace32.chatgpt.site/)

<p align="center">
  <a href="https://gowtham-banking-lab.quirkypeace32.chatgpt.site/"><strong>Walk With Gowtham</strong></a>　·　
  <a href="https://gowtham-banking-lab.quirkypeace32.chatgpt.site/#watch">Guided tour</a>　·　
  <a href="https://gowtham-banking-lab.quirkypeace32.chatgpt.site/#investigate">Make the decisions</a>　·　
  <a href="https://www.linkedin.com/in/gowtham-gowdan22/">LinkedIn</a>
</p>

## Would you release 51 units?

You can [explore the labs independently](https://gowtham-banking-lab.quirkypeace32.chatgpt.site/#projects) or follow my animated guide through seven decisions. Turn on voice for browser narration, or read along at your own pace.

Both books total **100**. One credits client A with **54**, the other with **48**. I built three connected projects to find out which number to trust, what happens when the network changes and how to recover a missing transfer without posting it twice.

| Try the project | What you can test | Inspect the implementation |
|---|---|---|
| [**Register**](https://gowtham-banking-lab.quirkypeace32.chatgpt.site/#register) | Change the amount and compare all three clients at event 18. | [C# and SQLite](https://github.com/EngineeredByTop-G/bank-infrastructure-lab/tree/main/register) |
| [**Change Lab**](https://gowtham-banking-lab.quirkypeace32.chatgpt.site/#change-lab) | Withdraw a route and see why HTTP success can hide a stalled commit. | [Linux, FRRouting and Terraform](https://github.com/EngineeredByTop-G/bank-infrastructure-lab/tree/main/change-lab) |
| [**Feed Recovery**](https://gowtham-banking-lab.quirkypeace32.chatgpt.site/#feed-recovery) | Lose both copies of an event, replay the gap and suppress a late duplicate. | [C++20 and UDP](https://github.com/EngineeredByTop-G/bank-infrastructure-lab/tree/main/feed-recovery) |

### Why I check delivery before latency

In three burst-loss trials, two feeds released just **747 of 15,000** events in order. Adding replay released **all 15,000**. The second configuration had a higher p99. The first measured only the small fraction that made it through.

[Explore all 108 trials](https://gowtham-banking-lab.quirkypeace32.chatgpt.site/#evidence) · [Read the 53 release checks](https://github.com/EngineeredByTop-G/bank-infrastructure-lab/blob/main/BUILD_STATUS.md) · [Run the source](https://github.com/EngineeredByTop-G/bank-infrastructure-lab)

<sub>Independent project with synthetic data. The browser models the decisions. The repository contains the native programs, raw traces and reproducible checks.</sub>
