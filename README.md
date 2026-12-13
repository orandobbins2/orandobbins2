# PowerShell for IT operations

I kept getting asked how many Microsoft 365 licenses were available, so I built an audit to answer that question. The interesting part was figuring out when two requests represented the same person and when a failed assignment still left someone with access.

**[Explore my IT Automation Portfolio →](https://github.com/orandobbins2/IT-Automation-Portfolio)** · Eight offline labs with synthetic data and 60 automated checks.

## Three problems I like solving

| Question | How I approach it |
| --- | --- |
| [How many more licenses do we need?](https://github.com/orandobbins2/IT-Automation-Portfolio/blob/main/Labs/Capacity.ps1) | Count each person once, account for existing access, and withhold the estimate if the inventory is incomplete. |
| [Can a job recover after an interruption?](https://github.com/orandobbins2/IT-Automation-Portfolio/blob/main/Labs/Dispatch.ps1) | Resume from a checkpoint, ignore repeated events, and preserve retries while a device is offline. |
| [Which workloads need investigation?](https://github.com/orandobbins2/IT-Automation-Portfolio/blob/main/Labs/Health.ps1) | Compare 95th-percentile CPU load with scheduling delays and flag gaps in the measurements. |

## Try the licensing demo

[Download the portfolio ZIP](https://github.com/orandobbins2/IT-Automation-Portfolio/archive/refs/heads/main.zip), extract it, and open `examples/Portfolio.html` in a browser. Choose **Capacity** and switch from **Baseline** to **Incomplete** to see why the estimate changes from three extra seats to a hold.

[Engineering walkthrough](https://github.com/orandobbins2/IT-Automation-Portfolio/blob/main/docs/Engineering.md) · [Test cases](https://github.com/orandobbins2/IT-Automation-Portfolio/blob/main/tests/Labs.Tests.ps1) · [10,000-user simulation](https://github.com/orandobbins2/IT-Automation-Portfolio/blob/main/tests/Scale.ps1)
