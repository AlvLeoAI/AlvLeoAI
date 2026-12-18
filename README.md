# Alvaro · AI Engineer

I build AI agents for payments, scheduling, and customer support. The question I keep coming back to is **what should an agent be allowed to decide?**

A model can choose a service or suggest an appointment. I use backend rules to authorize spending, database constraints to prevent double bookings, and audit records to explain what happened when a request timed out.

## Selected projects

### [Agentic Payments Lab](https://github.com/AlvLeoAI/Agentic-Payments-Lab)

What if a payment goes through but the response never arrives? In this simulator, the buyer keeps the funds reserved while it reconciles the outcome. The agent can't retry the charge on its own. Payment and delivery are tracked separately so a failed delivery doesn't trigger a second purchase.

### [Clinic Scheduling Agent](https://github.com/AlvLeoAI/Clinic-Scheduling-Agent)

Two patients can ask for the same slot at the same time. The model proposes options, the patient confirms, and PostgreSQL prevents overlapping appointments. I test that guarantee with a [concurrency demo](https://github.com/AlvLeoAI/Clinic-Scheduling-Agent/blob/main/scripts/demo_concurrency.py) that races two database connections. The synthetic clinic runs locally or in an AWS sandbox provisioned with Terraform.

### [SentinelDesk](https://github.com/AlvLeoAI/sentinel-desk)

What if the price changes while a trade is waiting for human approval? The model proposes a trade, and backend rules decide whether it needs review. When the reviewer signs off, SentinelDesk checks the latest price and spending limits again before releasing funds.

### [Agentic Policy Gateway](https://github.com/AlvLeoAI/Agentic-Policy-Gateway)

Two agents each request a 60% refund on the same payment. In this [reference design](https://github.com/AlvLeoAI/Agentic-Policy-Gateway/blob/main/SYSTEM_DESIGN.md), the model extracts the refund details. Deterministic rules decide whether to approve, decline, or refer each request for review. If the first refund is approved, the gateway reserves that amount, leaving only 40% available for the second.

## More work

| Project | Design decision |
| --- | --- |
| [Agent Transaction Monitoring](https://github.com/AlvLeoAI/Agent-Transaction-Monitoring) | Rules flag transactions. Claude adds an assessment for reviewers without changing the decision. |
| [Collections Voice Agent](https://github.com/AlvLeoAI/collections-voice-agent) | A Python state machine controls call flow and repayment offers. Speech adapters handle audio. |
| [Multi-Agent E-commerce Support](https://github.com/AlvLeoAI/multi-agent-ecommerce-support) | Specialized agents check payment evidence and escalate unresolved disputes to a human. |
| [Ticket Prioritization API](https://github.com/AlvLeoAI/ticket-prioritization-api) | The API combines sentiment analysis, keyword matching, and customer tier to assign each ticket one of four priority levels. |

## What I'm exploring

I'm working on distributed systems and observability, especially how to trace a single purchase across services and measure recovery time after a failure.
