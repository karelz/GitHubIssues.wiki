Here's list of potential work items based on [Architecture](https://github.com/karelz/GitHubIssues/wiki/Architecture#architecture-diagrams)

1. *[P1]* [Design DbIssues API](https://github.com/karelz/GitHubIssues/issues/147)
2. *[P1]* [Mock DbIssues API](https://github.com/karelz/GitHubIssues/issues/149)
3. *[P3]* [Explore DbIssues Implementation](https://github.com/karelz/GitHubIssues/issues/151)
4. *[P1]* [Design DbIssuesPopulation API](https://github.com/karelz/GitHubIssues/issues/152)



5. **Implement PullFromGitHub** to grab data from GitHub
    1. *[P1]* "**WebHook**" to get notifications from GitHub, send info into DbIssuesPopulation interface
    2. *[P1]* "**Give me delta**" for last x minutes - to compensate for missing notifications from "WebHook"
    3. *[P1]* Identify **which notifications were missed** by "WebHook" - note: we might have missed not the last notification, but the one before. Can we somehow easily detect that?
    4. *[P2]* **Pull timeline** for issues which need it, send into into DbIssuesPopulation interface
6. *[P2]* **Design DbUserPreferences API** (read and write)
7. *[P2]* **Mock DbUserPreferences API** in files
8. *[P3]* **Design DbNotificationsPopulation API** PullFromOurDb
    * Incorporate scenario: I remove one of my alerts and I (may) choose in UI to remove all its notifications right now (e.g. I added it yesterday and I didn't realize it is high-volume alert)
    * Be aware that some issues might be flagged by multiple "alerts", therefore we have to keep track of all alert-sources for each notification 
    * If I add new alert, I should have the option to populate it for certain time period retroactively



9. [TODO] [Implement NotificationDbWriter](https://github.com/karelz/GitHubIssues/issues/156)
10. [TODO] [Implement NotificationThirdPartyWriter](https://github.com/karelz/GitHubIssues/issues/157)
11. [TODO] [Implement NotificationEmailSender](https://github.com/karelz/GitHubIssues/issues/155)
12. [TODO] [Implement notifications web UI](https://github.com/karelz/GitHubIssues/issues/154)
13. [TODO] [Implement UserPreferences Web UI](https://github.com/karelz/GitHubIssues/issues/153)
