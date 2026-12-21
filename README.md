<a href="https://gowtham-banking-lab.quirkypeace32.chatgpt.site/">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (max-width: 940px)" srcset="./media/walk-small-still.webp">
    <source media="(prefers-reduced-motion: reduce)" srcset="./media/walk-still.webp">
    <source media="(max-width: 940px)" srcset="./media/walk-small.webp">
    <img src="./media/walk.webp" width="100%" alt="Walk with Gowtham. Open my live banking portfolio.">
  </picture>
</a>

<p align="center"><a href="https://gowtham-banking-lab.quirkypeace32.chatgpt.site/"><strong>Live portfolio</strong></a> · <a href="https://gowtham-banking-lab.quirkypeace32.chatgpt.site/#watch">Tour</a> · <a href="https://gowtham-banking-lab.quirkypeace32.chatgpt.site/#investigate">Investigate</a></p>

**Would you release 51 units?** Both books add up to 100. One says the client has 48, the other says 54. I built three labs to trace a missing transfer and recover it without paying twice.

<a href="https://gowtham-banking-lab.quirkypeace32.chatgpt.site/#register">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (max-width: 940px)" srcset="./media/register-small-still.webp">
    <source media="(prefers-reduced-motion: reduce)" srcset="./media/register-still.webp">
    <source media="(max-width: 940px)" srcset="./media/register-small.webp">
    <img src="./media/register.webp" width="100%" alt="Register. Open the ledger reconciliation lab.">
  </picture>
</a>

[**Try Register**](https://gowtham-banking-lab.quirkypeace32.chatgpt.site/#register) · [C# and SQLite source](https://github.com/EngineeredByTop-G/bank-infrastructure-lab/tree/main/register)<br>
Compare the balances at event 18. Repair the mirror, then see what changes after the transfer.

<a href="https://gowtham-banking-lab.quirkypeace32.chatgpt.site/#change-lab">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (max-width: 940px)" srcset="./media/change-lab-small-still.webp">
    <source media="(prefers-reduced-motion: reduce)" srcset="./media/change-lab-still.webp">
    <source media="(max-width: 940px)" srcset="./media/change-lab-small.webp">
    <img src="./media/change-lab.webp" width="100%" alt="Change Lab. Test a network failover.">
  </picture>
</a>

[**Try Change Lab**](https://gowtham-banking-lab.quirkypeace32.chatgpt.site/#change-lab) · [Routing source](https://github.com/EngineeredByTop-G/bank-infrastructure-lab/tree/main/change-lab)<br>
Withdraw the primary route. See why a healthy HTTP response can hide a stalled write.

<a href="https://gowtham-banking-lab.quirkypeace32.chatgpt.site/#feed-recovery">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (max-width: 940px)" srcset="./media/feed-recovery-small-still.webp">
    <source media="(prefers-reduced-motion: reduce)" srcset="./media/feed-recovery-still.webp">
    <source media="(max-width: 940px)" srcset="./media/feed-recovery-small.webp">
    <img src="./media/feed-recovery.webp" width="100%" alt="Feed Recovery. Replay missing events in order.">
  </picture>
</a>

[**Try Feed Recovery**](https://gowtham-banking-lab.quirkypeace32.chatgpt.site/#feed-recovery) · [C++ source](https://github.com/EngineeredByTop-G/bank-infrastructure-lab/tree/main/feed-recovery)<br>
Drop both copies of event 19, replay the gap and check that a late copy cannot post twice.

### What happened under burst loss?

Across three trials, two feeds delivered **747 of 15,000** events in order. With replay, all **15,000** arrived in order. The first setup looked faster because its latency figures left out most of the work.

[Explore 108 trials](https://gowtham-banking-lab.quirkypeace32.chatgpt.site/#evidence) · [Read the build report](https://github.com/EngineeredByTop-G/bank-infrastructure-lab/blob/main/BUILD_STATUS.md)

These projects use synthetic data. You can [run all three locally](https://github.com/EngineeredByTop-G/bank-infrastructure-lab) or [connect with me on LinkedIn](https://www.linkedin.com/in/gowtham-gowdan22/).
