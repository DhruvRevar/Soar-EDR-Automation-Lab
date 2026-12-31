# SOAR + EDR Automation Lab

Detection-to-containment workflow built with **LimaCharlie (EDR)**, **Tines (SOAR)** and **Slack**.

LimaCharlie detects credential-access activity (LaZagne) on a Windows endpoint, Tines sends the alert to Slack and email, and an analyst decides whether to isolate the machine. If they approve, Tines isolates the endpoint through LimaCharlie and confirms it worked.

📄 **Full write-up:** [docs/SOAR_EDR_Project.pdf](docs/SOAR_EDR_Project.pdf)

![Response flow](screenshots/01-response-flow.png)

## Why I built it

Generating alerts is the easy part. The harder part is what happens next: triage that changes depending on who is on shift, context spread across tools, and slow response. I wanted to build a repeatable alert-to-action flow with a clear human decision point, so containment is fast but never automatic.

## Tech stack

| Area | Tool |
|---|---|
| Endpoint | Windows 10 VM (VirtualBox) |
| EDR | LimaCharlie |
| SOAR | Tines |
| Analyst alerts and decisions | Slack, email |
| Attack simulation | LaZagne (credential access) |

## How it works

1. LaZagne runs on the Windows 10 VM and generates process telemetry.
2. A custom LimaCharlie detection rule fires on the activity.
3. The detection is sent to a Tines webhook through a LimaCharlie output.
4. Tines builds a readable alert (host, user, file path, command line, sensor ID, link back to LimaCharlie) and posts it to Slack and email.
5. A Tines approval page asks: **Isolate the machine?**
6. **Yes:** Tines isolates the endpoint using the sensor ID, checks the isolation status, and posts the result to Slack.
   **No:** Tines posts a message saying the machine was not isolated and needs further investigation.

## Detection rule

I built the rule from the real LaZagne process event in LimaCharlie, starting from LimaCharlie's public Windows process-creation template. It matches on:

- file path ending in `lazagne.exe`
- command line ending in `all` or containing `lazagne`
- the known LaZagne file hash

It is scoped to Windows new/existing process events, is case-insensitive, and is tagged as credential access. I checked it with LimaCharlie's rule tester before running it live.

![Detection rule](screenshots/02-detection-rule.png)
![Detection fired](screenshots/03-detection-fired.png)

## Playbook in Tines

![Tines story](screenshots/05-tines-story.png)

| Slack alert | Approval page |
|---|---|
| ![Slack alert](screenshots/04-slack-alert.png) | ![Approval page](screenshots/06-approval-page.png) |

## Results

After approval, the endpoint was isolated and the effect was confirmed in three ways:

- LimaCharlie showed the sensor's network access as **Isolated**
- a running ping from the VM switched to **General failure**
- the browser on the VM could no longer load sites (`ERR_NETWORK_ACCESS_DENIED`)

| Slack confirmation | LimaCharlie status | Ping after isolation |
|---|---|---|
| ![Slack isolated](screenshots/07-slack-isolated.png) | ![LimaCharlie isolated](screenshots/08-limacharlie-isolated.png) | ![Ping fails](screenshots/09-ping-after-isolation.png) |

## What I learned

- Build detections from real telemetry, not guesses, then test them before trusting them.
- Don't assume a response action worked. Check the result in the EDR and on the endpoint itself.
- A human approval step keeps disruptive actions deliberate while still making containment fast.

## Limitations

This is a controlled lab with one Windows endpoint and a known tool. A production rule would need tuning for false positives and for renamed binaries or different execution paths, and a real deployment would add stronger controls around credentials, approvals and case handling.

---

**Author:** Dhruv Revar · [LinkedIn](https://www.linkedin.com/in/dhruv-revar-642517254/)
