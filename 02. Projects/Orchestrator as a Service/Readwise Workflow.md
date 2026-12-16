---
type: how-to
project: "[[Orchestrator as a Service]]"
tags: [oaas]
---
# Readwise → Obsidian workflow

## One-time setup
1. **Readwise account + Chrome extension.** Install **Readwise Reader** ("Save to Reader") in Chrome. It saves the page and lets you highlight in place.
2. **Obsidian plugin.** Go to Settings → Community plugins → Browse → **Readwise Official** → Install → Enable → **Connect** (this logs in through the browser, so no token is pasted anywhere).
   - Base folder: leave as **`Readwise`** (vault root). All synced sources from any project land there.
   - Turn on **Sync automatically when Obsidian opens**. Optionally set an hourly sync frequency.
3. **Export formatting.** This lives on the Readwise website (plugin settings → "Customize formatting options"). Enable **YAML front matter** and add your document tags, so `#oaas` reaches Obsidian:
   ```
   category: {{category}}
   author: {{author}}
   url: {{source_url}}
   tags: [{% for tag in document_tags %}{{tag}}{% if not loop.last %}, {% endif %}{% endfor %}]
   ```
   Check the variable names against the formatting page's help panel, because Readwise may change them.

## Daily loop
| Step | Where | Do |
|---|---|---|
| Read | Chrome → Reader | Open the resource from its week note, then save it to Reader. Tag it `oaas` plus the week (`oaas-w05`). |
| Highlight | Reader | Highlight, and add a note to a highlight for your own take (`.h1`/`.qa` tags are optional) |
| Sync | Obsidian | Highlights land in `Readwise/Articles/<title>.md` |
| Connect | Resource note | Paste a wikilink to the synced Readwise note under **Highlights**. Fill in *Key takeaways* and *How it applies to our code*, then set `status: done` |
| Answer | Week note | Write the **Architect question** answer. It feeds the roadmap |

## Videos
- **YouTube** (talks, LangChain videos): save to Reader. It pulls the transcript and you highlight it like an article, so it syncs the same way.
- **Pluralsight / LangChain Academy / DeepLearning.AI**: Reader can't see these. Create a note in `Notes/` with Templater → **OaaS Video Note**, add timestamped bullets, and link it from the resource note.
- Hermes can pull YouTube transcripts into a note on request, if you want a searchable copy.

## Keep internal material out of Readwise
Readwise is a third-party cloud service. **Don't save Confluence pages, GHE code, the review HTML or telemetry to Reader.** For internal reading, take notes directly in `Notes/` and link the Confluence URL.

## Where things live
- `Learning Plan/`: one note per week, plus `Resources/` (one note per external source, with status/kind/format properties)
- `Notes/`: your own notes and video notes. The `Highlights.base` here lists Readwise items tagged `oaas`
- `Decisions/`, `Meetings/`, `Reviews/`: project working notes
