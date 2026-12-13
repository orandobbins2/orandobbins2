# PowerShell for IT operations

I build tools that help IT teams understand their Microsoft 365 and hybrid identity environments. I got started with a recurring question from colleagues: **How many licenses do we actually need to buy?**

## [License Intelligence](https://github.com/orandobbins2/License-Intelligence)

Two teams can request the same user, and a failed group assignment can coexist with a working direct license. My licensing audit grew out of the need to explain those discrepancies. This offline portfolio edition uses **10,000 fictional identities across eight departments**.

[![License Intelligence dashboard showing subscription utilization, assignment errors and new demand for a fictional tenant](https://raw.githubusercontent.com/orandobbins2/License-Intelligence/main/demo/dashboard.png)](https://github.com/orandobbins2/License-Intelligence)

**Try a scenario.** [Download the project](https://github.com/orandobbins2/License-Intelligence/archive/refs/heads/main.zip), extract it, and open `demo/License-Intelligence.html`. In **Demand planner**, select E5 and model 60 returned seats. Watch how the first 25 cover existing overuse and the remaining 35 reduce the new purchase.

[Explore the PowerShell engine](https://github.com/orandobbins2/License-Intelligence/blob/main/Engine.ps1) · [Read the calculation rules](https://github.com/orandobbins2/License-Intelligence/blob/main/Methodology.md) · [Review the 51 checks](https://github.com/orandobbins2/License-Intelligence/blob/main/Test.ps1)

## [IT Automation Portfolio](https://github.com/orandobbins2/IT-Automation-Portfolio)

Eight hands-on labs with synthetic data and 60 automated checks. Three good places to start:

| Operational question | Engineering approach |
| --- | --- |
| [Can a job recover after an interruption?](https://github.com/orandobbins2/IT-Automation-Portfolio/blob/main/Labs/Dispatch.ps1) | Resume from a checkpoint, ignore repeated events, and preserve retries while a device is offline. |
| [Which workloads need investigation?](https://github.com/orandobbins2/IT-Automation-Portfolio/blob/main/Labs/Health.ps1) | Compare 95th-percentile CPU load with scheduling delays and flag gaps in the measurements. |
| [Do these records describe the same device?](https://github.com/orandobbins2/IT-Automation-Portfolio/blob/main/Labs/Devices.ps1) | Correlate stable IDs across inventories and surface ambiguous matches for review. |

Both projects run offline with synthetic data. They require no company credentials or tenant access.
