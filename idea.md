# My Mentor: Personal Knowledge Brain

## Problem Statement

How might I turn long YouTube videos into a searchable, source-linked personal knowledge base that preserves the useful lessons and connects them across videos, without relying on my memory or rereading every transcript?

“Capture 100% of the knowledge” is a useful ambition, but no agent can guarantee that literally. Video access, transcripts, visuals, and interpretation can all be incomplete. A better promise is: **produce a thorough, timestamped learning record, show what was covered, and mark uncertainty or gaps clearly.**

## Language Support

My Mentor should accept video links and questions in **English, Hindi, or Hinglish**. It should understand Hinglish as Hindi-English code-switching, including Hindi written in Devanagari or Latin script.

Keep three language values distinct:

- **Source language:** the language or mix of languages actually spoken in the video.
- **Note language:** the language used to write the raw and processed notes.
- **Response language:** the language used to answer the user's question.

Detect source language from speech or transcript evidence, not from the title, channel, or the language of an AI-generated summary. A video may use more than one language; label that mix in the README Language column, for example, English + Hindi (Hinglish). Mark uncertain detection as needs-review.

Default notes and replies to the language the user requests. If they do not specify one, follow the language of their prompt. Preserve meaningful Hindi terms and code-switching, and explain a term when translation would lose its meaning. Keep names, source claims, and timestamp links traceable to the original video.

Future search should find relevant notes across Devanagari Hindi, Romanized Hindi/Hinglish, and English. Store transliterations or aliases where useful without replacing the original wording.

## The Idea

Paste a YouTube link to an agent that has the video-watching skill. The agent creates detailed raw learning notes. Those notes are kept as the permanent record of what that source contributed. A scheduled curator then reads new notes alongside the relevant existing knowledge, keeps useful source-specific details, and updates a small set of topic pages with genuinely new insights, examples, or disagreements.

The repo should work like a personal research library, not a pile of summaries. Every claim in processed knowledge should link back to the video and, where possible, a timestamp.

## Suggested Structure

```text
README.md
manifestation/
  Raw Knowledge/
    <video-title>.md
  Processed Knowledge/
    <video-title>.md
  Concepts/
    manifestation-principles.md
    limiting-beliefs.md
```

Use one primary category per video, with optional tags inside the file. Add more category folders only when the library needs them. Keep the category folder names simple and consistent.

- **Raw Knowledge** holds the agent’s source-specific notes. Treat these as the record of the video; don’t silently rewrite them during later synthesis.
- **Processed Knowledge** holds a structured synthesis for each video, so the unique contribution of that source remains easy to find.
- **Concepts** holds cross-video understanding. Add to a concept page when a video contributes something new, a useful example, or a meaningful disagreement. Skip an update only when it adds no new value; still keep and index the source-specific notes.

## A Video’s Journey

1. **Capture:** I paste a video link, optionally with a preferred note language. The agent uses the available video-watching skill and records the title, creator or speaker when available, URL, source language(s), publish date if available, and the video’s coverage limits.
2. **Create raw notes:** Save detailed, timestamped notes under a human-readable title. Include the core ideas, explanations, examples, terms, practical takeaways, and unresolved questions. Flag transcript-only or incomplete coverage instead of implying the whole video was observed.
3. **Categorize and index:** Choose a primary topic folder and add the source to the README table with links to its raw and processed records.
4. **Curate:** A nightly job looks for unprocessed raw notes, reads the matching existing processed and concept pages, and decides what the video adds.
5. **Update idempotently:** Create the video’s processed synthesis, then update only the relevant concept sections. Re-running the job should not add the same material twice. Preserve disagreements between sources instead of blending them into a false consensus.
6. **Review:** Keep a clear processing status or log so failures, uncertain classifications, and pages needing human judgment are visible.

## Processing Schedule

A nightly run at **2:59 a.m.** matches the idea. Decide which timezone that means before implementation. GitHub Actions schedules use UTC, so a fixed schedule can shift relative to local time during daylight saving changes. The schedule should process only queued raw files, and each run should be safe to retry.

Start with the least complicated scheduler that can reliably read and commit to the repo. GitHub Actions fits a repo-centered workflow; a local Claude Code or Codex scheduler may fit better if the video-watching skill or credentials only exist on the user’s computer. The video capture step and the overnight curation step can use different agents or runtimes as long as they share the same file format.

## README Index

Use one row per video. Suggested columns:

| Video title | Person / channel | Category | Raw knowledge | Processed knowledge |
|---|---|---|---|---|
| Example: Podcast about manifestation | Optional | manifestation | [Raw notes](manifestation/Raw%20Knowledge/example.md) | [Synthesis](manifestation/Processed%20Knowledge/example.md#summary) |

Link to the processed video synthesis or a specific section in a concept page. The source-to-processed links make the library easy to browse and keep provenance visible.

## Ideas Explored

1. **Source notebook:** One detailed note per video, organized by topic. This is the easiest useful first version and keeps every video’s unique contribution intact.
2. **Evergreen topic wiki:** Process each video directly into a small number of topic pages. This makes knowledge easier to reuse, but can bury which source said what and can merge conflicting claims.
3. **Source notes plus concept pages — recommended:** Keep raw and processed records per video, then update topic pages only with material that adds value. This balances traceability with cumulative learning.
4. **Question-led mentor:** Let me ask a question later and answer from the library with links to supporting videos. Valuable once the notes are searchable and well linked.
5. **Practice layer:** Generate reflection prompts, flashcards, or small experiments from processed lessons. Potentially useful, but it should come after the knowledge is trustworthy.
6. **Nightly curator as the main feature:** Automate classification, deduplication, and updates immediately. This saves effort only after the capture format and quality are stable; otherwise it automates inconsistency.

## Recommended Direction

Build **source notes plus concept pages**. Begin with a human-triggered video capture flow and a consistent Markdown template. The agent should create one raw note and one processed synthesis per video, then propose or make a small, traceable update to relevant concept pages. The README remains the front door.

This is a better starting point than using a nightly job to merge everything into one Markdown file. A single growing file becomes hard to navigate, and “same knowledge” can hide a valuable new example, qualification, or contradiction. Deduplicate at the concept level while preserving each video’s record.

Add the 2:59 a.m. automation once a few videos have been captured and the template works. First prove that the output is useful; then automate the repeatable curation.

## What a Good Note Should Do

- Explain the video’s main point and its supporting ideas in plain language.
- Preserve important examples and practical recommendations.
- Link key lessons to timestamps so I can return to the source.
- Separate the speaker’s claims from the agent’s interpretation.
- Name useful connections to earlier videos, as well as conflicts or novel ideas.
- State what could not be verified or covered.
- End with questions or actions that help me use the lesson.

## MVP Scope

- One repo with a README index.
- A small number of topic folders, each with **Raw Knowledge**, **Processed Knowledge**, and **Concepts**.
- One Markdown template for source notes with separate source-language and note-language metadata, plus a lightweight template for concept pages.
- A manual link-to-notes flow that uses the existing video-watching skill.
- A repeatable processing status, such as `unprocessed`, `processed`, or `needs-review`.
- A simple duplicate check that updates concept pages only when the new source contributes something.
- Provenance links from concept claims back to a video and timestamp.

## Key Assumptions to Validate

- [ ] The video-watching skill can access enough of each video to make detailed notes; compare several notes against the actual videos.
- [ ] Timestamped, source-linked notes are more useful to revisit than a single polished summary; try asking the library questions after adding a few videos.
- [ ] Topic folders and concept pages stay understandable as the number of videos grows; test the structure with several unrelated topics.
- [ ] An unattended agent can reliably read and write the repo and detect already processed notes without duplicating content.
- [ ] The chosen scheduler can run at the intended 2:59 a.m. timezone and access the same video and repository capabilities.

## Not Doing Yet

- **Promise literal 100% recall:** The output should disclose coverage and uncertainty; completeness must be checked against the available source.
- **Build a custom video-watching tool:** Use the existing skill first and learn where it falls short.
- **Generate quizzes, flashcards, embeddings, or a chat UI:** Add these only after the Markdown library proves useful.
- **Let the nightly job rewrite raw notes:** Keep source records stable so later synthesis remains auditable.
- **Force every video into an existing category or concept:** Allow `needs-review` when classification is unclear.
- **Treat duplicate ideas as duplicate videos:** Keep the source record, and deduplicate only repeated concept content.

## Open Questions

- Should “raw” mean the video skill’s detailed notes, a transcript, or both when available?
- What note length and structure feel detailed enough without becoming difficult to scan?
- Should new concept-page updates be committed automatically, or left for review at first?
- Which runtime has access to the existing YouTube skill: local Claude Code/Codex, GitHub Actions, or a split workflow?
- Does 2:59 a.m. mean Chicago local time year-round or a fixed UTC time?
- What should happen when a video has no usable transcript, is unavailable, or relies on important visual demonstrations?
