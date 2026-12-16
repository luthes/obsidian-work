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
- Demo

## Notes
* Involve me me in SLC/Architecture
	* Test Bed Integration
	* Memory Integration
* Every agent that we're built is built with Test & Eval Day 1
	* This is from the AI Monitoring team, so we need to start working on that
* Need to move folks into OaS from LLM Router service.
	* We should review what is the current state
		* AI Monitoring is there
		* Test Bed Integration is there
* 100s of Agents with Many Teams
	* Scalability/Durability/Reliability must be Crisp.
* Must be _better_ like, a ton better, than Autopilot orchestrator
	* make a doc with differences.
* Yash says hooked up to all these systems...
	* We should have tests for all these systems. Yash says they're integrated, but are they tested and working, do we have agent examples for each one? Like small agents, as a single example.
* Matt's really going to bat for us, so we're good.

**Questions:**
* Deprecating Testbed and moving to AI Monitoring
	* We see testbed already implemented
	* Will hand over to AI Monitoring.
* We should have a few people on test & eval integrations ourselves.
	* How can I implement this?
## Actual Demo
* Some webpage with setting up the Runbook
	* Maybe this should be in Confluence
	* Can we do the command autofill from the docs in Confluence? Maybe not?
* Agents are reporting to AI Monitoring
	* APM & Monitoring (Mind Staging NR1 Account)
	* All hooked into LLM Evaluation, AI Tools, AI Agents, etc.

**Other stuff**
* Monetization Drop Dead date is Dec 18, so we need to be done by then
* Scalability, Stateless Services, Stateful Services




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