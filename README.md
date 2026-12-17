# Haggle

**AI-assisted carrier recovery · Eranova AI Hackathon · Second place**

<img src="assets/haggle-dashboard.jpeg" width="100%" alt="Haggle dispatch desk: a dropped load from Columbus, OH to Fort Worth, TX on a map with carrier terminals, four carrier negotiations by text, and the carrier's phone view.">

Haggle is a team-built prototype for recovering a shipment when a carrier drops a load shortly before pickup. Four of us built it in six hours against a demo transportation management system at Eranova's AI hackathon in Charlotte.

## The workflow

When a carrier drops a load the day before pickup, Haggle texts four backup carriers, negotiates a rate, and books the winner.

**Pricing guardrail.** The agent writes the texts, but it does not choose the price. Code checks each offer against a ceiling; an offer above it goes to a dispatcher for approval. This separates conversational negotiation from pricing authority.

## Outcome

Our four-person team made over 100 commits during the hackathon and took second place. The project was built collaboratively, including with Alessio, for the event hosted by Eranova.

## More context

This repository is a project case study, not a runnable demo or a copy of the team's source code. The [hackathon post](https://www.linkedin.com/feed/update/urn:li:activity:7527219184653680640/) includes the original account and project imagery.
