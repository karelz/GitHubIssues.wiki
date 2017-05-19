Here's list of potential work items based on [Architecture](https://github.com/karelz/GitHubIssues/wiki/Architecture#architecture-diagrams)

1. *[P1]* **Design DbIssues API** (abstraction) (app pulling info) - special library 
[#147](https://github.com/karelz/GitHubIssues/issues/147)    
    * We should define list of scenarios with the API design
    * Data model can reuse/copy of existing DataModel in current tool
    * Long-term (*[P3]*) we will want also ability to do general queries on the DbIssues - e.g. EVER, ASOF [date], etc. 
 [#148](https://github.com/karelz/GitHubIssues/issues/148)
2. *[P1]* **Mock DbIssues API** via files (for testing)
3. *[P3]* **Explore DbIssues implementation** options - which database is best? CosmosDB, Azure Tables?
4. *[P1]* **Design DbIssuesPopulation API** (abstraction)
5. **Implement PullFromGitHub** to grab data from GitHub
    1. *[P1]* "**WebHook**" to get notifications from GitHub, send info into DbIssuesPopulation interface
    2. *[P1]* "**Give me delta**" for last x minutes - to compensate for missing notifications from "WebHook"
    3. *[P1]* Identify **which notifications were missed** by "WebHook" - note: we might have missed not the last notification, but the one before. Can we somehow easily detect that?
    4. *[P2]* **Pull timeline** for issues which need it, send into into DbIssuesPopulation interface
6. *[P2]* **Design DbUserPreferences API** (read and write)
7. *[P2]* **Mock DbUserPreferences API** in files
8. *[P3]* **Design DbNotificationsPopulation API**
    * Incorporate scenario: I remove one of my alerts and I (may) choose in UI to remove all its notifications right now (e.g. I added it yesterday and I didn't realize it is high-volume alert)
    * Be aware that some issues might be flagged by multiple "alerts", therefore we have to keep track of all alert-sources for each notification 
    * If I add new alert, I should have the option to populate it for certain time period retroactively
9. [TODO] **Implement PullFromNotfications**
    * Sends emails if desired
    * Unclear if it does anything for web UI beside a thin layer/interface (REST?), so that UI doesn't have to go directly into DB schema (which could change eventually)
10. [TODO] **Implement notifications web UI** (like email)
11. [TODO] **Implement UserPreferences web UI** (to set which notifications to deliver and how)
    * Advanced: Enable repo-wide queries/notifications for users who have write-permissions to the repo
