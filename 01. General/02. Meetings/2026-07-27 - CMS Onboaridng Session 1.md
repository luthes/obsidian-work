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
- Hey team. Wanted to kick off some formal KT on CMS/Memory starting with the fundamentals, then we'll follow up with a deeper dive for those who want to go further. We'll record these sessions to make onboarding easier going forward. Feel free to add anyone I may have missed!  
  
Agenda:  
- Architecture overview  
- Add / search / scope - full walkthrough  
- Scope model - concepts overview  
- RBAC / AMS  
- Observability - Instrumentation + NR1  
- Q&A
## Notes
* OVerall Architecture
	* Hybrid - Sliing Window of context + Conversation summary
	* Short Term Memory stored in ValKey
		* Once summarizations have happened, the memory is pushed to Long Term
			* every 3k tokens.
	* Long Term in... Two different system
		* Stored in RAG system (Atomic Facts)
			* 
		* Second Knowledge Graph
	* Mem Button
		* Saves to Account/User Memory
	* Background Job for STM
		* There is a background job that takes summarys and pushes to LTM, serves as catch all to catch summaries
	* Button is _always_ LTM
* AMS + Scope
	* Manual flow is always user scope. 
	* User/Account Scope gets pulled into context window at each chat message 
	* Issues with Multi-user/Agent-Created/System created memories
	* The read path might go for change, for V2, this is being thought through: If principal scope, it will bring in the data from org + principal scope. If account scope, it will bring in the data from org + account scope. If org scope, it will bring in the data from org scope only.
* Observability
	* APM -> SErivces -APM -> context-managemment
		* All in Account 1
		* Some data in different parts.
	* No Custom Events for memories
		* Should be this sprint.
	* CMS On-call Runbooks
* Questions
	* If Summary Count Mod 2 -> Push to Short Term, what if we don't get two summarizations?
		* Background Job
	* RAG parts, I need to understand better, but I don't even have permissions to check it.
	* What parts are going to go wrong?
	* OpenSearch login to AWS, through the console.
* Create **AI Platform Context Management** section
## Notes from Gemini
**

Jul 27, 2026

## CMS Deep Dive - Session 1

Invited [Tanmay Agarwal](mailto:tagarwal@newrelic.com) [Zach Schweinfurth](mailto:zschweinfurth@newrelic.com) [Emmanuel Gonzalez](mailto:egonzalez@newrelic.com) [Jayaram Pradhan](mailto:jpradhan@newrelic.com) [Abhinav Aryan](mailto:arajaryan@newrelic.com) [Carlos Asmadt Calderón](mailto:casmadt@newrelic.com) [Steven Luther](mailto:sluther@newrelic.com) [Matthew Olsen](mailto:molsen@newrelic.com) [Timothy Martin](mailto:timothymartin@newrelic.com) [Yashpal Ahlawat](mailto:yyashpal@newrelic.com) [Jing Li](mailto:jingli@newrelic.com)

Attachments [CMS Deep Dive - Session 1](https://calendar.google.com/calendar/event?eid=MnZoMDE5dnB0NDg1NjQ0cGI3aDAyNDZsNGYgc2x1dGhlckBuZXdyZWxpYy5jb20)

Meeting records [Transcript](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?usp=drive_web&tab=t.wematiwfbtar) (Some recordings unavailable)
### Summary

The team reviewed the Context Management System architecture and defined future documentation and observability strategies.  
  
System Architecture Overview  
The Context Management System uses a hybrid approach of short term memory via sliding windows and long term memory stored in knowledge graphs. This dual storage ensures efficient information retrieval across thread, user, and organization levels.  
  
Memory Injection Controls  
The system processes data through authorization layers and automated summarization thresholds. A key decision was made to allow manual memory injection through the user interface to bypass standard wait times.  
  
Documentation and Observability  
Participants agreed to centralize runbooks within the AI platform space to ensure they remain updated living documents. The team also planned to develop centralized dashboards for monitoring failure metrics as adoption increases.

### Next steps

- [ ] [Abhinav Aryan] Migrate Documentation: Transfer the context management and runbook files from the current resource group to the AI platform space.
- [ ] [Yashpal Ahlawat] Create Dashboard: Consolidate critical system metrics and failure points into a unified monitoring interface to enhance incident visibility.
- [ ] [Abhinav Aryan] Review Accounting: Evaluate the current platform location for token telemetry data and perform the required migration.
- [ ] [The group] Update Runbook: Document procedures for accessing and cleaning up keys within the system runbook.
- [ ] [Steven Luther] Create Onboarding Document: Develop a central reference file outlining system access and observability details. Store this under the AI platform context management subdirectory to ensure a centralized location.
- [ ] [Steven Luther] Share Recording: Distribute the session recording to the team for reference.
### Details

- Meeting Purpose and Onboarding Goals: Steven Luther convened the meeting to facilitate team onboarding for a new engineer. Steven Luther emphasized moving beyond just reading documentation by holding deeper, interactive sessions to ensure team alignment on current systems and practices, noting that documentation does not always capture the full reality of existing implementations ([00:00:04](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.piemvesl5e8x)).
- Context Management System Overview: Abhinav Aryan introduced the current Context Management System, which aims to bridge knowledge gaps within agent threads by allowing agents to reuse information without requiring the user to repeat it ([00:01:40](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.ozkr3f6sjpx6)). The system categorizes information into two layers: short-term memory, which is scoped at the thread level to maintain immediate context, and long-term memory, which is built over time and stored in a persistent database accessible across different threads, organizations, and user accounts ([00:02:50](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.bxlstd3pt2f7)).
- Short-Term Memory Architecture: Abhinav Aryan explained that the short-term memory utilizes a hybrid approach consisting of a sliding window of recent conversation history and regular summarization ([00:02:50](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.bxlstd3pt2f7)). When conversation content reaches a 1.5k token threshold, the system triggers a summarization to prevent context pollution from older, irrelevant data, maintaining a summary checkpoint to manage the recent history loop ([00:04:07](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.i9d3pcubbcxc)).
- Long-Term Memory Push Process: Abhinav Aryan detailed the transition of data from short-term to long-term memory, which occurs automatically after two summarizations are completed. Because pushing data to long-term memory—which involves calling Large Language Models (LLMs) to generate facts and graphical relations for a graph database—is a resource-intensive process, this two-summarization threshold (approximately 3k tokens) helps reduce costs and latency ([00:05:20](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.9lvm30khhq8e)).
- RAG and Knowledge Graph Distinctions: Steven Luther questioned the storage overlap between Retrieval-Augmented Generation (RAG) and knowledge graphs. Abhinav Aryan clarified that RAG systems are utilized for storing atomic facts for semantic search, whereas knowledge graphs are used to store relations between different entities, allowing the system to connect related concepts that atomic facts might miss, such as multiple services experiencing similar throughput issues ([00:06:44](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.ugzjvlz5j18u)).
- Memory Retention and Data Lifecycle: Abhinav Aryan explained that short-term memory is stored in AWS (Amazon Web Services) with a fixed two-day time-to-live (TTL) to manage data persistence. Long-term memory is stored in a persistent database governed by user-configured retention policies, ranging from 30 to 90 days. To ensure no data loss, a background job processes short-term memory as it nears its TTL, ensuring that any information not yet pushed to long-term storage is captured ([00:07:45](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.ckj2wb9xzgy4)).
- Summarization Tunability: Steven Luther inquired about the possibility of tuning summarization thresholds, such as the 1.5k token limit ([00:09:02](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.2490n4gtlrac)). Abhinav Aryan confirmed that these values are currently configurable at the service level, though the team noted that making these configurations adjustable at the agent or tenancy level would be feasible in the future ([00:10:07](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.ww1xhzeidr8s)).
- Injection Architecture and Authorization: Abhinav Aryan outlined the injection process, noting that requests to the Context Management System (CMS) first pass through a platform validation layer for system identity and API keys. Following this, the request proceeds to the Authorization Management Service (AMS) to verify user capabilities and permissions before the data is stored in short-term memory ([00:11:12](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.aekfbyr2zq5h)).
- Manual Memory Injection: Abhinav Aryan highlighted that users can bypass the automatic summarization and threshold process by manually pushing memory to the long-term database via a button in the UI chat panel. This allows immediate availability of important conclusions or reliable findings in subsequent threads without waiting for automatic background pushes ([00:12:30](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.j7rw2g7o75e7)) ([00:15:34](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.6n97z4cbio57)).
- Background Job Logic for Memory Cleanup: Steven Luther asked about scenarios where the automatic threshold is never reached ([00:13:37](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.5xnnnppvrc80)). Abhinav Aryan explained that a background job functions as a catch-all, clubbing existing summaries and recent history to push them to long-term memory, ensuring that data is never lost, regardless of whether specific summarization milestones are met ([00:14:41](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.5nkvoy1x0zef)).
- Defining Memory Scopes: Abhinav Aryan described three levels of memory scope: user, account, and organization ([00:17:37](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.qqjt8wql2tl6)). While manual injections default to the user scope, users with appropriate permissions can save memories to account or organization scopes, making that information accessible to other users within the same account or organization, respectively ([00:16:37](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.mzs9rns10b93)).
- Retrieval Process Across Scopes: Abhinav Aryan explained that when a user initiates a conversation, the agent pulls from three sources: the user's specific memory, and any accessible account-level or organization-level memories. The system performs an authorization check to ensure the user has the required capabilities to read higher-level (account or organization) memories before aggregating the data to answer the prompt ([00:18:45](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.58bs7xy31h9i)) ([00:27:07](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.535ow4vagfrw)).
- Handling Alert-Triggered Memories: Steven Luther asked about saving memories generated by asynchronous alert triggers ([00:21:49](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.shcu6r7vdq9b)). Jayaram Pradhan and Abhinav Aryan explained that currently, these are not pushed because they lack a clear user context and could lead to noise, though they discussed a future strategy where agents might extract facts that an admin could then promote to account or organization levels via a human-in-the-loop process ([00:23:12](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.s7ycwcy1lpyq)) ([00:26:11](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.yixebp9a27ay)).
- Retrieval and Search Mechanisms: Abhinav Aryan detailed the retrieval architecture, which involves parallel calls to fetch short-term data (recent history) and long-term memory (atomic facts and relations) via semantic search. These retrieved contexts are then combined and provided to the agent to formulate a response ([00:28:22](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.lzfnqkccccyj)).
- Role-Based Access Control and Dashboarding: Abhinav Aryan explained that capabilities are defined in the Authorization Management Service (AMS), which dictates who can read, modify, or delete memories at different scopes. A dedicated dashboard allows users to view stored facts and relations, with deletion permissions strictly enforced based on the user's administrative role (e.g., account vs. organization admin) ([00:29:34](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.y4n1roel6dep)).
- Observability and Telemetry: Tanmay Agarwal and Jayaram Pradhan clarified that while the system tracks token usage and internal transaction data, there is currently no customer-visible auditing or telemetry for when memories are added or promoted. The team discussed prioritizing these features for a potential version 2 (V2) release rather than modifying the current version ([00:33:53](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.hmahdwz834im)).
- Runbooks and Documentation: Jayaram Pradhan and Abhinav Aryan agreed to move the current runbooks and Context Management Service documentation to the AI platform space to ensure centralization ([00:36:48](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.4q31j1ieeq5w)). Jayaram Pradhan emphasized that runbooks must be treated as living documents that are updated after every incident to reflect new learnings ([00:37:48](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.n31gniaimupf)).
- Centralized Dashboard and Failure Monitoring: Steven Luther proposed the creation of a centralized dashboard to monitor key failure points, such as latency or connection counts, rather than requiring manual investigation through Application Performance Monitoring (APM) tools. The team acknowledged the value of this, with Yashpal Ahlawat suggesting that collating failure metrics would be useful as system adoption grows ([00:38:42](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.roqjuxxhqoqz)) ([00:40:52](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.zfcjgofohb8j)).
- System Access and Onboarding Documentation: Steven Luther committed to creating a comprehensive onboarding document to guide new team members through system access, observability, and CMS processes ([00:44:03](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.sx1gojo4wbbu)). Jayaram Pradhan requested that this, and all future platform-related documentation, be maintained within the AI platform context management subdirectory to keep resources organized ([00:45:11](https://docs.google.com/document/d/1zCBnrY6mkCaAfnIPP0zfhQmtoyu168nqPs98KS_Au3M/edit?tab=t.wematiwfbtar#heading=h.prmq0xmw007a)).
**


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