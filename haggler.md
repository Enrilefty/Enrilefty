# Haggler

**AI Commerce Gallery hackathon · Auto repair quote comparison**

After a collision, a driver can get several repair quotes that are hard to compare. Our hackathon team built Haggler to let a driver delegate the back-and-forth while keeping the final decision in their hands.

## What the prototype does

1. The driver submits damage photos and chooses what matters, such as the fastest repair or the best available offer.
2. The driver’s agent asks independent shop agents for quotes. It can ask them to explain differences or make a better offer.
3. The server enforces each shop’s preset approval limits. When an offer goes outside those limits, a person can approve, counter, or decline through Slack.
4. The driver reviews the options and confirms their choice. Bookings were simulated in the prototype.

## How it was built

A Node.js and TypeScript server handled quotes, approval limits, and the sequence of actions. ZooWork hosted the agents. Slack handled owner decisions and BAND mirrored the negotiation. One design choice was to bind a human approval to a specific version of an offer, so that approval would only apply to the offer the person saw.

The project was an experiment in delegating negotiation while keeping pricing rules and final decisions under human control.

[Back to the portfolio](README.md)
