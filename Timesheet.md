### 2026

|--|--|--|--|
|--|--|--|--|
|6/17 | 3.75 hrs | 24 miles | updated kpos5, kposdb at kenai dock. |
|6/25 | 2 hrs | 18 miles | updated kpos8 at rec center. |
|6/30|3 hrs | 24 miles | updated passenger, updated kpos2, downgrade stringio |
| 7/1| 0.5 hrs |27 miles |dropped off boxes| 
|7/6|  3 hrs | 30 miles | bug fixes and printer testing at rec center|
|7/7|  2 hrs | 35 miles | testing at shacks NB, SB, kenai dock |
|7/8|  3.25 hrs | 30 miles | Fixed kpos1 network config, set up cameras at NB |
|7/11|  1 hrs | 0 miles | Research receipt issue (upgrade to midnight) |
|7/11|  3 hrs | 37 miles | Fix receipt issue, NB parking cam link, deployed updates to all shacks |
|7/16|  2 hrs | 37 miles | Implement party size default change, deployed update to all shacks |
|8/10|  2 hrs | 28 miles | Data dump at rec center |
| | | | |

Updated gems (notably updated puma from v3 to v6 and sass to sassc). 

Ran these commands on kpos5:
```
# Update your current system
sudo apt update
sudo apt upgrade -y
sudo apt dist-upgrade -y
sudo apt autoremove --purge -y

# Install the upgrade tool
sudo apt install update-manager-core

# Perform the upgrade
sudo do-release-upgrade
```

Got a message saying there is nothing to update to:
```
Checking for a new Ubuntu release There is no development version of an LTS available. To upgrade to the latest non-LTS development release set Prompt=normal in /etc/update-manager/release-upgrades.
```
Determined that there isn't an upgrade path from 24.06 to 26.04. Repeated the same process on kposdb.

Merged updated gemfile into master branch and redeployed to kpos5. Not sure if I need to deploy to kposdb (there isn't a deploy config, but it was last released on 2025-07-19)

### 2025

|--|--|--|
|--|--|--|
| 2/24/25 | 1.5 | set up ubuntu and started ruby/rails setup 
2/25/25 | 1.5 | ruby/rails setup, mysql 
2/27/25 | 0.25 | checked old VM for kpos changes 
3/1/25 | 1 | checked other old VM, fixed db migration 
|3/2/25|0.5| backed up database from other dev vm|
|3/5/25|0.75|backed up db from kposdb, imported db backup|
|3/9/25|1.5|updated ruby, rails and dependent gems. Attempted deploy to localhost on dipnet5 computer|
|3/14/25|1.5|troubleshoot local deploy|
|3/17/25|0.5|troubleshoot local deploy|
|3/19/25|1|updated kposch to ubuntu 16|
|3/22/25|2|updated kposch to ubuntu 18, troubleshoot deploy|
|3/24/25|0.75|troubleshoot deploy|
|3/27/25|.5|updated kposch to ubuntu 20|
|4/1/25|.5|deploy, set up npm|
|4/9/25|.25|removed old kernels from kposch|
|4/11/25|.5|upgraded kposch to ubuntu 24|
|4/15/25|.25|upgraded open-vm-tools on kposch|
|4/16/25|.75|fixed asset precompile on kpos5|
|4/22/25|1.25|fixed deploy on kpos5|
|5/3/25|0.25|troubleshoot styles|
|5/4/25|2|fix styles, troubleshoot mysql|
|5/5/25|0.25|fix mysql|
|5/11/25|1.5|back up and examine config files that weren't upgraded|
|5/12/25|.25||
|5/13/25|1.5|Updated gems, testing, found signout bug|
|5/15/25|1.25|testing, fixed signout bug, reboot kposdb|
|5/16/25|1.25|contacted Marvin, followed setup steps|
|5/18/25|5.5|apache2 config, call with Marvin|
|5/19/25|4.5|apache2 config, kiosk mode|
|5/20/25|1|apache2, passenger troubleshooting|
|5/21/25|1.5|troubleshooting, fixed apache|
|5/22/25|0.5|upgrade kposdb|
|5/23/25|1.25|finished kposdb upgrade, merged kpos code|
|5/25/25|4|heroku, tides table|
|5/26/25|4|tides table, dipnet-admin upgrade|
|5/27/25|1.5|dipnet-admin upgrade, heroku deploy|
|5/28/25|1.5|test at city hall|
|5/29/25|2|fix credit card reader|
|5/30/25|1.5|fix credit card reader|
|5/31/25|3|fix credit card reader, dipnet admin|
|6/1/25|2.5|simulate locations|
|6/5/25|1.75|printer testing at rec center|
|6/7/25|2.5|printer testing at rec center, nb video button|
|6/11/25|1.75|printer testing at rec center|
|6/16/25|0.75|set up clone|
|6/17/25|0.25|set up clone|
|6/18/25|1.75|printer testing at rec center|
|6/21/25|0.25|fix chromium issue on clone computer|
|6/22/25|3.25|printer testing at rec center|
|6/25/25|4|clone computers at city hall, set up dipnet1 at rec center|
|6/29/25|1|fix weather and tides on dipnet app|
|6/30/25|2.5|set up computer at north beach, south beach|
|7/1/25|2.25|set up computer at city dock|
|7/2/25|2.25|configure computer at north beach, south beach|
|7/7/25|3|configure cameras at north beach, fix dipnet app|
|7/8/25|2|fix dipnet app fish counts, thumbnails|
|7/9/25|5.5|fix/upgrade kposdb, configure shacks, fix app|
|7/10/25|1|Add service to south beach, fix accordions on iphone app|
|7/11/25|1|fix receipt issue for day use tents|
|8/5/25|0.5|data dump|
|--|--|--|