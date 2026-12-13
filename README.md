# Infrastructure engineering and IT automation

I use PowerShell and Excel to investigate infrastructure health, automate deployments, and plan licensing purchases. My first licensing tool grew out of a question colleagues kept asking me. **How many licenses do we actually need to buy?**

## [License Intelligence v2](https://github.com/orandobbins2/License-Intelligence)

A failed group assignment can coexist with a working direct license. I built this audit to trace both paths before recommending a purchase. The offline demo uses **10,000 fictional identities across eight departments**. Explore department costs, review individual seats, and test a six-month capacity forecast.

[![License Intelligence dashboard showing projected E5 consumption, annual costs and purchase decisions for a fictional tenant](https://raw.githubusercontent.com/orandobbins2/License-Intelligence/main/demo/dashboard.png)](https://github.com/orandobbins2/License-Intelligence)

**Try a scenario.** [Download the project](https://github.com/orandobbins2/License-Intelligence/archive/refs/heads/main.zip), extract it, and open `demo/License-Intelligence.html`. In **Demand planner**, select E5, enter **60** under **Reclaim from review**, and calculate. The first 25 seats cover existing overuse. The remaining 35 go toward 182 new requests. The order falls from **207 to 147 seats**, avoiding **$40,320** in annual purchases at the illustrative rate.

[Explore the PowerShell engine](https://github.com/orandobbins2/License-Intelligence/blob/main/Engine.ps1) · [Read the calculation rules](https://github.com/orandobbins2/License-Intelligence/blob/main/Methodology.md) · [Review the 80 checks](https://github.com/orandobbins2/License-Intelligence/blob/main/Test.ps1)

## [Virtual Infrastructure Licensing](https://github.com/orandobbins2/Virtual-Infrastructure-Licensing)

**When does the more expensive edition cost less to buy?** In this Excel model, switching one host to Standard uses licenses already on hand and reduces the Windows Server purchase by **$6,400**. The example uses invented prices, 12 fictional hosts and 107 VMs. I checked the allocation against all 4,096 edition combinations.

[See the decision for node-11](https://github.com/orandobbins2/Virtual-Infrastructure-Licensing/blob/main/Environments.png) · [Download the Excel model](https://github.com/orandobbins2/Virtual-Infrastructure-Licensing/raw/refs/heads/main/Licensing.xlsx) · [Try retiring a guest](https://github.com/orandobbins2/Virtual-Infrastructure-Licensing#try-a-retirement)

## [VMware Health](https://github.com/orandobbins2/VMware-Health)

**Is the VM busy, or is it waiting for CPU time?** Compare daily and weekly 95th-percentile load with normalized CPU Ready across 120 simulated VMs. In **CPU analysis**, compare `vm-003` with `vm-024` to see how missing measurements change the diagnosis.

[View the dashboard preview](https://github.com/orandobbins2/VMware-Health/blob/main/demo/Preview.png) · [Run the investigation](https://github.com/orandobbins2/VMware-Health#reproduce-an-investigation)

## [Wireless Rollout](https://github.com/orandobbins2/Wireless-Rollout)

**Did the device actually connect?** In this 120-device simulation, 75 pass the configuration check and 55 have a verified connection. Investigate the 20 follow-ups, then replay a failed deployment to see why the rollback preserves an existing profile.

[View the rollout preview](https://github.com/orandobbins2/Wireless-Rollout/blob/main/demo/Preview.png) · [Trace retries and recovery](https://github.com/orandobbins2/Wireless-Rollout#walk-the-evidence)

All four projects run offline with synthetic data. No tenant access or company credentials are needed.
