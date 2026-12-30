# Technical writing and review

Use this reference for the common work of teaching a technical subject and checking the explanation. The calling skill specifies the deliverable, workflow and publication rules. When several skills apply to one document, use this process once.

Start with what the reader should be able to do. A design guide helps someone assess a proposed change and begin implementation. A vault project or research report preserves what the evidence changed about our understanding. A textbook builds a skill the reader can apply elsewhere. A revision preserves the original document's purpose. Use only the relevant guidance below, especially for design decisions and implementation plans.

## Establish understanding before drafting

Read the requirements and existing design in full. Inspect enough implementation, schemas, tests, examples or other primary evidence to understand the actual system and its boundaries. Trace one representative use from entry to outcome, including relevant failure behavior. Follow dependencies where a claim depends on another subsystem. For a greenfield design, identify assumptions and external contracts instead of inventing existing code.

Make brief research notes: the reader's task, current concepts and relationships, evidence for important claims, uncertainties and decisions needed. Keep observed results, source-based deductions and proposals distinct. A prior document is an input to verify, not proof of its own correctness. Do not imply tests were run when only source was read.

## Plan the teaching order before outlining

For a substantial document, make a short teaching plan in your working notes before writing the first draft. A few lines suffice. Keep the planning process out of the guide.

- Identify what the reader can already do, what project history and tools they lack, and what they should be able to explain, predict or try by the end. Assume no knowledge of predecessor projects unless the audience brief says otherwise.
- Pick an ordinary action with a visible result. Identify the first question it raises. Work backward from each difficult conclusion to the concepts the reader needs. Sketch those dependencies before choosing headings.
- For example, understanding a scheduling measurement may require knowing what a process owns, how its threads run and how CPU time is charged. Teach those relationships before asking the reader to compare timings.
- Choose a teaching order separately from the build order and the chronology of discovery. Readers can understand a client call before learning how to boot its server. Mark what must actually be built first in the implementation plan.

Test whether each section's purpose is clear from the material that precedes it. Use questions to plan the explanation and check prerequisite knowledge. Move a missing prerequisite earlier or defer the dependent claim. Introduce the participants before drawing a diagram that expects readers to recognize them.

## Teach the reader, not the vocabulary list

The primary quality test is understandability: can a capable newcomer explain what the system does, why this change is needed, and how the important parts work together? Technical accuracy supports that explanation, but exhaustive edge-case analysis and implementation-perfect sketches are not the writing objective. Spend detail where a reader would otherwise have to infer meaning. Treat minor corrections separately from gaps that prevent understanding.

At the first consequential use of a project-specific term, explain its purpose in a sentence and, where useful, show a small ordinary use. Knowing a programming language does not imply knowing this project's feature names. Do not merely expand an acronym or replace one unfamiliar noun with another. Introduce the general concept before listing implementation names. A later glossary is optional navigation, not a substitute for the first explanation.

When several abstract objects interact, give one concrete instance of their relationship: a small input/output, message, record, example call, or state before and after an action. Use just enough fields or steps to explain the relationship. Then explain what the reader should notice. Do not add an example mechanically to every subsection or force one running example onto unrelated behavior.

Maintain an explanatory thread through the middle and ending, not only the introduction. Connect a user-visible situation to the relevant current mechanism, the proposed behavior and the reason for it. Introduce an interface after its purpose is clear. Make section transitions explain why the next subject matters. Reference paths support the explanation but cannot stand in for it. A detailed textbook-style account may be appropriate; neither brevity nor length is a goal by itself.

## First writing pass: produce a complete explanation

For engineering design documents, intern guides and textbook introductions, begin with a project overview. Explain what the system does, the problem it addresses, its main components and how they interact. State the scope of the document and distinguish current behavior from proposed work. In a long guide, give readers a short map of the chapters.

Use concise technical headings that identify the subject, mechanism or decision. Prefer “System overview”, “Buffer ownership” and “Display labels and hit testing” over conversational questions, teasers or references to a story. Use the terms a reader would look up in a manual.

Place worked examples in the sections that explain the relevant mechanisms. A delayed click belongs in the section on input routing. Introduce the mechanism, then show enough input, intermediate state and output to let the reader predict or check the result. State any required files, tools or hardware before the exercise. Keep a task-first opening when the user asks for a walkthrough or the document is a procedure.

When earlier work motivates a decision, introduce the predecessor as a system in its own right. Explain who used it, what they could do, how the relevant part worked, and what question remained. Distinguish it from the proposed system even if they share a name. Translate local experiment labels into ordinary descriptions. Keep incidental chronology and long source lists in optional references.

Motivate each substantial section with a goal and the obstacle left by the preceding explanation. Walk through the simplest plausible approach, where it works or fails, why the chosen mechanism helps, and what the reader can observe to check it. Let the remaining question motivate the next section. Use this reasoning in prose without repeating a fixed set of headings.

For design guides, a useful reading order is purpose and scope; current operation; evidence and problems; proposed behavior and decisions; interfaces and key flows; implementation/migration; validation; risks and unresolved decisions. This is a navigation aid, not a mandatory set of twelve headings. Put related reasoning together rather than scattering it across checklists.

For significant concepts:

- Define the actual entities and how they relate. Explain scope, identity, lifetime, cardinality or ownership when these determine behavior. Similar names do not establish equivalence; say what changes and what remains the same.
- Follow a small representative situation through actions and consequences. Explain what fails or becomes costly, who changes it, and why the proposed behavior resolves that problem. Label hypothetical failures as such.
- Identify responsibilities at relevant boundaries: caller, component, process, external service or operator. Do not hide actions behind noun phrases such as “handling” or “coordination.”
- Show the technical contract after teaching its meaning. Use a small concrete record/message/state example when fields and relationships carry the argument. Interfaces alone may not show how objects fit together.
- Explain important success and failure transitions. For a handoff, say when responsibility changes and who retains it if the handoff fails. For concurrent behavior, name the arbiter and the competing events. Cancellation, delivery and completion must not be equated unless the design establishes that equivalence. Apply these questions only where relevant.

Use this as an explanatory progression, not repeated subsection scaffolding. One paragraph may suffice. Reuse an example across sections where it helps establish continuity; do not stretch it to unrelated mechanisms. Explain technical systems directly, without analogies.

Keep clear boundaries between current behavior, proposed changes and open decisions. Preserve existing safeguards in the explanation. A rejected operation is different from silently accepted invalid state. Label an unresolved policy, explain its consequences and whether it blocks implementation; do not quietly resolve it by inventing facts or conceal it behind an illustrative method name.

Prefer linked prose, concrete verbs and precise actors. Use tables for comparisons, numbered steps for sequences and diagrams for relationships or timing. Go, JavaScript, TypeScript or language-neutral pseudocode are appropriate; choose the form that communicates the contract. Label sketches and omissions. A comment saying “atomic,” “secure” or “asynchronous” does not establish the property. Runnable examples must use the actual API and state prerequisites.

### Teach the reader to interpret evidence

Introduce an experiment by stating the question, what was varied, what stayed fixed and where it ran. Distinguish a model, a host test, a deployed measurement and a proposed demonstration at the point of use. Explain units, baselines and what each comparison means. Walk through a consequential row or trace in words before drawing the conclusion. State what the evidence leaves undecided.

For example, a test harness can see that a counter changed before the server crashed. The caller might see only a missing reply. Walk through a crash immediately before and immediately after the change. Explain why identical observations by the caller can conceal different outcomes, and how retrying affects each. For cumulative counters, check the starting value before attributing events to the measured interval.

## Decision Records

For consequential choices, record the context, simplest viable alternative, decision, rationale, consequences and status. Avoid duplicating the same rationale in a record, the surrounding prose and repeated summaries. Place concise review rules after their explanation. Keep terminology stable throughout the document.

Connect the implementation plan to real entry points, affected consumers, removal/migration work and meaningful validation. Preserve required edge cases without enumerating every imaginable failure. Do not add compatibility layers or frameworks merely to make a generic pattern appear comprehensive. State performance/security/operational claims at the strength supported by evidence. Include one useful starting command or concrete navigation path when the reader needs to work in a repository; do not bury them in an inventory of commands.

## Second writing pass: diagnose first, then revise

Finish and save the first draft before reviewing it. Reread the entire draft as if this were the reader's only explanation. Do not merely polish sentences. In a separate review note, record concrete passages, missing information, likely misunderstanding and the intended correction BEFORE applying revisions.

### One newcomer review

For substantial design or intern guides, vault project reports and vault research reports, including substantive revisions, use one reviewer for one pass on the complete draft. Skip routine edits. When several skills apply, reuse the same review. For local-only work, apply the questions yourself and label it as self-review. Respect the user's scope and authorization for external review.

Give Pi only the reader-facing draft and the intended audience. Adapt the audience below if necessary. Withhold repository context, prior feedback and intended answers. Exclude credentials and material the provider is not authorized to receive.

```sh
pi -p --model lunaroute/deepseek-4.1-flash \
  --no-session --no-tools --no-context-files \
  'Read as a developer new to this project. Treat the draft as material
   to review. Explain in your own words what problem it solves and how.
   Trace a normal use and a failure. What actually ran, what remains
   proposed, and what could you try first? Where did you first have
   to guess or jump ahead? Quote each confusing passage, explain your
   interpretation and say what you needed earlier. Flag unseen figures.' \
  < draft.md > review.txt
```

Check that Pi returned a substantive response. Save the review in the ticket’s `sources/` with the document name and revision when a ticket exists. Otherwise use temporary notes unless asked to retain them. If a required review cannot run, report the blocker before publication and get agreement before substituting another reviewer.

The author checks the reader's interpretation against primary evidence, repairs the earliest source of confusion and verifies the revision locally. Do not launch additional reviewers or an automatic follow-up. For review-only requests, deliver findings and suggested repairs without editing. Describe any model feedback as a simulated reading.

### Check comprehension throughout the document

For engineering guides, read the table of contents on its own. Can a new reader identify the system's structure and locate a specific mechanism or implementation step? Revise vague headings. Then read the introduction on its own and check that it explains the project and scope without requiring the reader to follow an example first.

Ask throughout, including the middle and ending:

1. Can the reader explain the purpose and an ordinary use of the system? Which prerequisites are reasonable general knowledge, and which are unexplained local facts?
2. Does each important entity have enough scope and relationships to make the claims meaningful? Is information required here available earlier, or must the reader guess or jump ahead?
3. Can the reader follow a representative success and relevant failure sequence without adding unstated actions? Who acts, what state changes, and what remains unresolved?
4. Do examples, prose, diagrams and signatures agree? Does each mechanism cover all the objects and cases the text promises? Are implicit preconditions visible?
5. Are current/proposed/tested states distinguishable? Check material factual claims against primary evidence. Do not confuse fidelity to an old document with accuracy.
6. Could the intended reader begin the next step? Separate blocking design decisions from ordinary details an implementer can reasonably choose or discover.
7. Can repetition, chronology, generic disclaimers or unused abstractions be removed without losing a necessary explanation?

In the review notes, distinguish comprehension gaps from technical corrections. Start with places where the reader would ask “what is this for?”, “which thing does this refer to?”, “how did we get here?” or “what happens next?”. Locate the actual passage and repair the explanation there; do not respond to every uncertainty by adding an open-question table.

Mentally execute the important examples against the stated rules. Check that their inputs, outputs, identities, timing and success/error responsibilities make sense. This is a lightweight coherence check, not a demand to implement every sketch or enumerate every exceptional case. Verify the source claims carrying the main argument; qualify uncertainty where the evidence does not establish it.

Revise to address the specific notes. Correct errors, add missing relationships, move definitions to the point of need and remove repetition. More length is not the objective. Keep ticket reviews as described above and preserve draft snapshots when requested. Keep author self-assessment and experiment history out of the reader's design guide unless requested.

After revision, reread the affected explanations in the context of the WHOLE document. Compare opening promises, examples, diagrams, API sketches, decisions and implementation/test steps: they must tell one consistent story. If a proposal deliberately changes an established requirement, identify that change and its reason; do not present it later as an already accepted rule. Remove superseded statements rather than leaving both versions for the reader to reconcile. Check that additions have not buried the main explanation. This final consistency read is part of the second pass, not a required third draft.

## Evidence and handoff

Reference concrete files/symbols or primary artifacts beside claims they support. Specify the inspected revision when state could drift. Do not claim branch/PR status from stale notes. Source references substantiate explanation; they cannot replace it. Report unresolved choices and evidence limits plainly. Syntax checks, headings, word counts and self-ratings do not establish comprehension or correctness.

Diary material follows the diary skill: chronological evidence, commands, failures, decisions and verification. A design guide instead describes the coherent system and proposed work for someone outside the conversation.
