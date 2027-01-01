# arclay-uptime

External heartbeat for the public services of [Arclay](https://arclay.tn), among them [Automatic QA](https://automatic-qa.arclay.tn). A GitHub Actions schedule checks every endpoint in `endpoints.txt` every 10 minutes. It runs outside the host it watches, so it still alerts when the whole host is down. The on-host status console cannot do that.

- A failing endpoint (three tries, 15 s apart) opens one issue labelled `outage` and assigns it to the owner. GitHub emails the assignee.
- When every check passes again, the issue is closed with a comment.
- To prove the alert path, run the workflow manually with `test_alert` on. Close the resulting issue by hand, or let the next scheduled run close it.
