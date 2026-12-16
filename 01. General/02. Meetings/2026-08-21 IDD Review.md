---
date: 2026-03-11
type: Meeting
meetingType: general
summary:
teams:
projects:
attendees:
  - "[[Steven]]"
tags:
---
## Preperation
- [ ] Prepare for Meeting

## Agenda & Files
- Synthesis needs to generate the exact same words. LLM not in curator
	- "No LLM" bit removed from the IDD
	- We will need a CDD for the Synthesis part/Curator
	- Reduce cost/LLM cost.
	- Evaluate things/test things basically.
-  Latency Concerns
	- We need to avoid costs, but latency came up a few times yesterday.
	- Right now we're
- Ongoing process - We'll move forward, and things may change
- What language would we write this in
	- Python
- Agent Agnostic
	- Claude/Gemini don't have multipel agents (false) -- they do have multiple agents, each "session" is it's own agent
	- Each agent we write today is on top of our agent metrics.
		- Give flexibility to the client, be explicit.
	- Carlos: Memories from one agent useless for another agent
		- Also maybe not true.
	- Currently use we Agent ID to say this agent is the one for the memories.
- Last Items we need to discuss is integrations 
- CDDs Needed
	- Classifier
	- Noise Reduction
	- Reconciliation
- Metrics and KPIs are not recorded in this
	- What are the SLAs?
- Tags
	- Let's try not to use LLM-created tags
- Try to follow the principle of "Single Responsibility"

### TODO Items
- SLC review must start as soon as dev work starts
	- I'll take the lead on this
- Developer Guide / Onboarding
- Runbooks
- CDDs Needed
	- Classifier
	- Noise Reduction
	- Reconciliation (Curator)
#### Agent to Agent (A2A) Communication
* Synapse primary agent communication path
* 




## Notes
* Note
	* Some notes



![[Meetings Action Items.base]]

##### Confluence/Google Doc Template
###### Purpose
Why we are here
###### Inputs
Doc / backlog / design / decisions
###### Questions to answer
The 2–4 things that must be resolved
###### Decisions needed
What should be finalized today
###### Next steps / owners
Who does what by when