---
title: "Notion as Shared Memory for All My AI Agents"
datePublished: "2026-12-25"
slug: "notion-shared-memory-ai-agents"
coverImage: "/images/notion-shared-memory/00-hero-shared-brain.svg"
cover: "/images/notion-shared-memory/00-hero-shared-brain.svg"
tags:
  - "AI Agents"
  - "Agentic AI"
  - "Notion"
  - "MCP"
  - "Technical Product Management"
excerpt: "Every AI agent I use has its own siloed memory, so I repeat the same context everywhere. Notion's open-source Lore turns Notion into one shared, human-readable memory layer every agent can read and write through MCP — with expiring facts and measured results."
---

# Notion as Shared Memory for All My AI Agents

![Hero image: several AI agents connected to one shared memory hub](/images/notion-shared-memory/00-hero-shared-brain.svg)
*One shared brain for every agent — the idea behind Notion's Lore.*

I run more than one AI agent in my daily work. One lives on my home machine and handles always-on tasks. Another helps me write, plan, and research. A coding agent helps me build. Each one is useful. Each one also has the same annoying problem: it only knows what *it* has seen.

I tell one agent about a decision I made. The other agent has no idea. I correct a fact in one place, and the wrong version still lives somewhere else. I repeat the same context again and again — my projects, my preferences, my constraints — like onboarding a new employee every single morning.

Recently I read Notion's own post, "Building Shared Memory for AI Agents in Notion," and I cannot stop thinking about the idea: **use Notion as the shared memory layer for all your agents.** Not a new database. Not a new startup tool. The notes app many of us already live in, turned into the one place every agent reads from and writes to.

This post explains how that works, why it is attractive, where it honestly falls short, and the practical pattern I would use.

## The problem: every agent is an island

Today, most agents keep memory in their own silo. A chat app remembers your chats. A coding agent remembers your repo. A personal assistant remembers your calendar. None of them share.

![Diagram: three agents, each with its own isolated session memory and no sharing between them](/images/notion-shared-memory/01-siloed-agents-problem.svg)
*Siloed memory: every agent starts from zero, and facts drift apart.*

This creates three practical problems. **Repeated context:** every new agent starts from zero, and you re-explain the same background, slightly differently each time. **Inconsistent facts:** one agent thinks a project is active, another thinks it was parked, and both act confidently. **No compounding:** the promise of agents is that they get better the longer they work with you, but if learning is trapped inside each tool, switching tools means starting over.

We solved this before in software. Imagine if every application kept its own copy of customer data with no shared database. Agent memory is at that early stage now. The fix is a shared memory layer that belongs to the user, not to any single agent vendor. The interesting question is: what should that layer be built on?

## Notion already built this: Lore

Notion's answer is a tool called **Lore** — open source under the MIT licence, shared and persistent memory for agents, backed by Notion.

The problem Lore targets is exactly the one above. When an agent session ends, four kinds of knowledge usually disappear with it: **experiential knowledge** a future agent cannot infer and would have to rediscover, **follow-up tasks** noticed along the way, **decision records**, and **procedures** — the small workarounds that are too minor for a full skill but too useful to lose.

A Lore vault is a Notion page with five databases:

- **Projects** — the project, person, team, or agent scope
- **Topics** — the subject areas inside that scope
- **Memories** — narrative context, notes, procedures, and tasks
- **Entities** — named things the memory graph can refer to
- **Facts** — structured subject–predicate–object assertions

Agents access the vault through MCP tools. Humans access the same information through Notion directly — after all, every memory is just a Notion page — or through a CLI. Hooks are meant to make the standard path hands-off: a session starts with relevant context, fetches or stores memories as needed, and quietly saves new information in the background.

![Architecture diagram: Claude Code, ChatGPT and a custom agent connect through MCP to a Notion Lore vault with Projects, Topics, Memories, Entities and Facts databases; a human reads and edits Notion directly](/images/notion-shared-memory/02-lore-architecture.svg)
*Lore architecture: every agent talks to one Notion vault through MCP, while humans keep direct access.*

My favourite design decision is about cleanliness. Notion is blunt about it: the first bad version of a memory system is "a junk drawer with an API." So in Lore, **facts expire by default** and need continual reinforcement to stay relevant. Relationships like *supersedes* and *conflicts_with* make updates explicit instead of silently overwriting. Memory is something you maintain, not something you accumulate forever.

![Memory lifecycle diagram: an agent writes a fact with provenance and expiry, later sessions retrieve it, reinforcement keeps it alive, otherwise it expires; changed facts supersede or conflict explicitly](/images/notion-shared-memory/03-memory-lifecycle.svg)
*The memory lifecycle: write with provenance, retrieve at session start, reinforce or expire.*

And they measured it. On a 500-query retrieval test using the open SkillRet dataset, Lore achieved 84% success. In 149 paired scenarios on tasks just outside model capability, the agent with seeded memory passed 102 times, against 82 without memory. That is the difference between memory as a feature checkbox and memory as a measured capability.

![Bar chart: 82 task passes without memory versus 102 passes with seeded memory across 149 paired scenarios, with 84 percent retrieval success on 500 queries](/images/notion-shared-memory/04-lore-benchmark.svg)
*Lore's measured lift: 102 passes with memory vs 82 without (149 paired scenarios).*

## Why Notion is attractive

**It is human-readable and editable.** This sounds small and is actually huge. Memory you can read is memory you can trust, debug, and govern. When an agent behaves strangely, you can open the database and see which fact misled it.

**Your notes already live there.** For many knowledge workers, Notion is already the second brain: project notes, meeting records, plans. Shared agent memory built on top of that means agents work with the same source of truth you do, instead of a parallel copy that drifts out of date.

**Permissions and sharing already exist.** Notion workspaces have pages, sharing controls, and access levels. You can give an agent access to a work memory database without exposing personal pages. It is not perfect least-privilege, but it is far better than an all-or-nothing memory blob.

**Search and structure are built in.** Databases give you properties, filters, and views: show me all active projects, all decisions from this month, all facts marked low-confidence. That structure is exactly what memory governance needs.

**It is vendor-portable at the agent layer.** Agents come and go. If memory lives in your Notion, swapping one agent for another does not erase what the system has learned about you.

## The honest limitations

Now the part the demos skip.

**API rate limits and latency.** Notion's API is built for apps, not for high-frequency agent loops. Rate limits apply, and every read or write is a network call with real latency. An agent that wants to check memory fifty times in a task will feel this. The pattern has to be: read once at the start, write once at the end — not chatty access.

**No native vector search.** Notion search is keyword-based. Agents often need meaning-based retrieval: "find memories related to this situation," even when the words differ. Notion does not give you embeddings out of the box. For a personal-scale memory this may be fine; for thousands of memories, retrieval quality becomes the bottleneck, and you may need to mirror memory into a vector index.

**Structure discipline is on you.** A Notion database is only as good as its schema and hygiene. If agents write free-form junk into it, shared memory becomes a shared junk drawer — and now every agent is confused by the same junk. You need clear rules: what qualifies as a memory, required fields like source and date, and regular human review. Lore's expiring facts help, but they do not remove the need for maintenance.

**Privacy needs care.** Putting your memory in a cloud notes app means trusting that platform with sensitive context, and being careful about which agents get access to which pages. One over-permissioned integration can expose everything. Scope access narrowly, and keep truly sensitive facts out.

**Conflicts still happen.** Two agents can write contradictory facts. Notion will happily store both. Conflict resolution — whose fact wins, and how you know — is a policy you must design, not a feature you get free. Provenance fields and a simple rule (facts stated by the user outrank facts inferred by agents) go a long way.

## How it compares with the alternatives

**Vector databases** (the classic RAG memory) win on retrieval scale and meaning-based search. They lose on transparency: you cannot easily read, edit, or delete a specific wrong memory. Best when memory is huge and mostly machine-consumed.

**Markdown files in git** win on simplicity, portability, and version history. They lose on permissions, structured querying, and non-technical usability. Best for developers running a personal setup.

**Dedicated memory services** are purpose-built for agents, with extraction, deduplication, and retrieval handled for you. They lose on lock-in and visibility — your memory lives in someone else's system, in their format.

**Notion** wins on the human side: readable, editable, already adopted, structured enough. It loses on raw retrieval power and API performance. For personal and small-team agent systems — where trust and inspectability matter more than scale — that is a trade I would take.

## A practical pattern

Here is the setup I would actually run, whether with Lore or a simpler home-grown version:

1. **Start small.** Lore's five databases are a good target shape, but resist building everything on day one. Each memory needs, at minimum: the fact, its source (user / agent name), the date, a confidence level, and a status (active / superseded).
2. **Agents read at session start.** Pull active facts and relevant project state into context. One read, not fifty.
3. **Agents write with provenance.** Every new memory says who wrote it and why. No anonymous facts.
4. **User statements outrank agent inferences.** When facts conflict, the human's version wins; the other gets marked superseded, not silently deleted.
5. **Let facts expire.** Borrow Lore's best idea: a fact that is never reinforced should fade, not mislead a future agent.
6. **Human reviews weekly.** Ten minutes scanning new memories, fixing errors, deleting junk. This review loop is what keeps shared memory trustworthy.
7. **Scope access per agent.** Each agent sees only the databases it needs. Least privilege, always.

## The TPM takeaway

If you manage AI products, here is the framing I would take into your next planning discussion: **models are becoming commodities; memory is becoming the moat.**

Any team can call the same frontier model. What they cannot copy is the accumulated, governed, user-owned memory of how a person or a company actually works. The product that owns the memory layer owns the switching cost — and if it is built with real governance and human visibility, it also earns the trust.

Notion as shared memory will not be the final architecture for everyone. At enterprise scale you will want vector retrieval, stricter permissions, and dedicated infrastructure. But as a starting point — visible, editable, already in your workflow, and now backed by a measured open-source implementation — it might be the most practical shared brain an agent user can build today.

The agents are ready to share. It is time their memory did too.

---

*I publish one blog post and one video every week on AI agents, platforms, and product management. Next post: why your AI bill is counted in tokens.*

**References**
- Notion, "Building Shared Memory for AI Agents in Notion" — the post that started this
- Lore on GitHub: github.com/makenotion/lore
- Video walkthrough: "Notion Second Brain Is Here" by Moritz | AI Systems (youtube.com/watch?v=3L5I_HPoGbA)
- Notion co-founder Akshay Kothari on shared memory for agents (youtube.com/watch?v=7W6k30d1boc)
