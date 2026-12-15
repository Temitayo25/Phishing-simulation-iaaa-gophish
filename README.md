# Phishing Simulation, Credential Misuse and Identity Protection (IAAA Model)

**Author:** Ajayi Temitayo Eniola
**Project:** Completed at Metro Innovation Hub
**Period:** August to September 2025

> **Safety notice:** This was a controlled simulation run in a lab against test accounts that I owned and controlled. No real users, real credentials, or production systems were involved. Do not run phishing simulations against anyone without explicit written authorization.

## Overview

This report documents a controlled phishing simulation. It shows the real-world risk of phishing and social engineering, and it checks how well the **IAAA model** (Identification, Authentication, Authorization, Accountability) limits the damage when credentials are stolen.

The simulation covered four stages:

1. Building a phishing campaign.
2. Capturing test credentials.
3. Using those credentials to attempt access.
4. Showing how logging and accountability measures detect and record the activity.

## Lab environment

| Component | Purpose |
|---|---|
| GoPhish | Phishing campaign management, email templates, landing pages, and results tracking |
| Kali Linux (VirtualBox VM) | Attacker-side lab machine |
| Gmail test mailbox | Target mailbox used to view the received email |
| Windows Event Viewer | Defensive logging and investigation |

## 1. The phishing attack

**Objective:** simulate a phishing attack that steals user credentials (an identity).

- A phishing email was written to look like a corporate IT request ("Action Required: Review your Microsoft account security").
- The email contained a link to a fake login portal hosted on the lab's GoPhish server.
- The campaign was launched against a list of test users.

### The email as received

The message arrived in the test mailbox with an urgent subject line and a "verify your account" call to action, which are classic social engineering cues.

![Phishing email in the test mailbox](screenshots/02-phishing-email-received.png)

### The fake login portal

Clicking the link opened a fake Microsoft sign-in page served by the lab server.

![Fake login portal](screenshots/03-fake-login-portal.png)

## 2. Campaign results

The GoPhish dashboard recorded the outcome for the three test users:

| Emails sent | Emails opened | Links clicked | Data submitted | Emails reported |
|:---:|:---:|:---:|:---:|:---:|
| 3 | 3 | 3 | 3 | 0 |

![GoPhish dashboard results](screenshots/01-gophish-dashboard-results.png)

All three test users opened the email, clicked the link, and submitted credentials. None reported the message. The sample is very small, so these numbers show that the attack works, not what real-world click rates look like.

## 3. Credential misuse

Captured test credentials show how quickly a phishing success turns into account compromise.

![Test credentials entered into the fake portal (email redacted)](screenshots/04-test-credentials-entered.png)

After submission, the victim is sent on to the real Microsoft site, so nothing looks wrong to them.

![Page reached after the form was submitted](screenshots/05-post-submission-page.png)

<!-- TODO: add a screenshot or notes showing the captured credentials being used for an access attempt -->

## 4. Defense phase

**Objective:** show that logging and monitoring can detect and help investigate this kind of activity.

I used the Windows Event Viewer Security log, filtered to **Event ID 4624** (successful logon), to review authentication events around the time of the simulated misuse.

![Windows Event Viewer filtered to Event ID 4624](screenshots/06-event-viewer-logon-events.png)

## 5. IAAA analysis

| IAAA stage | Result in this simulation |
|---|---|
| **Identification and Authentication** | Bypassed. The user supplied valid credentials to the attacker, so the password alone could not protect the identity. This is the weakness that user training has to address. |
| **Authorization** | Held up. Access controls limited what the compromised test account could reach, which reduced the "blast radius". This is a technical control that worked. |
| **Accountability** | Held up. Logs created an auditable trail of the account's activity, supporting detection and investigation. This is how an organization responds. |

## 6. Recommendations

1. **Mandatory security awareness training** focused on spotting phishing attempts and reporting them.
2. **Multi-factor authentication (MFA).** It would have made the stolen passwords insufficient on their own, stopping the attack at the authentication stage.
3. **Review and harden authorization policies**, enforcing least privilege everywhere.
4. **Validate SIEM logging**, making sure all critical authentication and authorization events are collected and alerted on.

## Conclusion

The simulation showed that phishing can defeat identification and authentication on its own. It also showed why layered defenses matter: strong authorization limits the damage, and accountability through logging makes detection and investigation possible. MFA and user training are the most important fixes for the gap this exercise exposed.

## Limitations

- Only three test users took part, so the results are illustrative, not statistically meaningful.
- The environment was a controlled lab with test accounts and does not represent a full production network.
- The detection work covers a single log source (Windows Event Viewer), not a full SIEM deployment.

## Related work

- [Adaptive phishing simulation framework](https://github.com/Temitayo25/adaptive-phishing-simulation-framework): my Python project for authorized phishing awareness simulations.
