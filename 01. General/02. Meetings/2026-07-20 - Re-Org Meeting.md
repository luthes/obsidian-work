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
- [ ] Matt will tell Zach and I we're moving under Manny (Emmanuel Gonzalez)
- [ ] Notify others of... Other stuff?


## Agenda & Files
- Simple Presentation
- Demo
## Notes
* better agile proccesses
	* Change design docs
	* Sprints and stuff
	* We want buy in on the stuff that product gives us
* Some changes here
	* "Hope this makes life better for engineers"
	* Amit working with HR to make changes in Workday
		* Parts of DATAOS around ingestion will be moving to Kranthi
		* All of DataOS is under Kranthi
	* We will continue to own parts of the platform (back bown of AI systemes, Data Lake)
	* Slow rollout why is this taking so long
	* Need to define priorities first, and then we can talk about how we separate deliverables.
	* deversify across regions so we get better support over time.
		* some of the us team needs help fixing things, and it'd be better if some of those fixes are happening in us hours so we don't wait for turn around
		* diversify knowledge to solve problems faster. 
* Questions
	* Question: AI Platform will be owned by Matt, like all components?
		* Synapse
		* Memory
		* MCP
		* Nerd Completeion / LLM Gateway
	* Answer: Causal type stuff moving to ML Team
		* Anything Platform (MCP, Orchestrator) move to us
		* Commonality to New Relic (Internal stuff)
		* Jayaram seems very skeptical of this
		* Teams starting to launch their own AI stuff, and drives COGs up
			* monetization RAG, MCP, etc.
		* We need services evceryone can use and gain value from that. 
	* Question: Manny: THe pieces that the team owns today (Memory, RAG, MCP, Synapse), what else would the team have to watch and maintain in production?
	* Answer:
		* Everything we currnetly have plus NRAI
		* Maybe:
		* Orchestrator
		* AI Adjacent stuff?
		* Place to persist data
		* We want a wholistic solutioin that a team can build on
		* We won't build agents, but we want others to build agents.
	* Question: Collaboration infrastructure? Panel + Database and Backend that works on that. That's very interwtwied with NRAI infra
	* Answer: Dpeends on Cloud Services. (Obvious Matt doesn't know what this is). 
		* Followup: Frontend Shrekanth, backend that supports all of this. 
		* We can own this probably
		* Follow Up: Through this panel, we allow teams to get through NRAI completion. For example: for example when Alerts wants to connect, they connect through that channel, but is a platform that allows teams to go through stuff?
* Just wants to address the elephant in the room. HR should be making all the changes this week. We'll get more clarity as we move forward. If we have any questions or concerns just let Matt know.
* Question from Rahil: Anything I can do while this is happening? Seems like a good reorg, lots of folks moving under Matt. Anything he can do to keep momentum going?
	* Craft up requirements, and we work with his counterpart on Product. Strong Partnerships. Ambiguous items. 
	* EMs + Leads have to understand what we're building
	* Inter Team Dependencies and issues with that. More of a program management thing
* Matt will start putting stuff on the calendar, doesn't want to impose too m uch change this week.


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