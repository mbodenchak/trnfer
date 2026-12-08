# trnfer

Worked for 15s

What you're describing is essentially a living matter status sheet: something between a case summary, an attorney briefing, and an operational handoff document.

I would distinguish it from a traditional case summary. A traditional case summary explains what happened. What you need should also explain:

* Where the matter currently stands.

* What issues are actively being addressed.

* What we have committed to doing.

* What we are waiting on from others.

* What deadlines and events are approaching.

* Who is involved and in what capacity.

* What has recently changed.

* What an attorney or paralegal taking over the matter needs to know.

Ideally, someone unfamiliar with the matter could spend two or three minutes reading it and be sufficiently oriented to participate in a conversation about it.

The challenge with using AI to generate this from emails is that it needs to reconcile information across correspondence, rather than simply summarize individual messages. An action item identified three weeks ago may have been completed, superseded, delegated, or abandoned in a subsequent email. The AI needs explicit instructions to account for that.

### 1\. Working with NetDocuments AI

I reviewed NetDocuments' current documentation for its ndMAX Legal AI Assistant. Several features are particularly applicable to what you're trying to accomplish.

| Feature                  | Application to your workflow                                               |
| ------------------------ | -------------------------------------------------------------------------- |
| Multi-document analysis  | Synthesize correspondence, pleadings, orders, and internal memoranda.      |
| Source citations         | Trace reported facts and action items back to their originating documents. |
| Prompt Library           | Save a standardized matter overview prompt for repeated use.               |
| Think Longer             | If available, use deeper reasoning when reconciling numerous documents.    |
| Smart Answers            | If enabled, search the repository for additional relevant information.     |
| Word document generation | Generate an editable matter overview and save it back into NetDocuments.   |
| Word template generation | Produce consistently formatted overviews across matters.                   |

Interestingly, NetDocuments published a guide on November 18, 2026, specifically covering the generation of case status memoranda in Word. Its document generation Skills are currently part of its Early Access Channel, so your firm may not have them enabled. ndMAX Studio +3

I would start with the regular AI Assistant and establish a reliable prompt before experimenting with the other features.

### 2\. Master prompt — Matter Overview v1.0

I've designed this to be reusable across matters, with some consideration for education law and administrative proceedings, without restricting it to those practice areas.

# MATTER OVERVIEW AND STATUS REPORT

## Objective

Act as an experienced litigation support paralegal assisting an attorney or paralegal in quickly becoming familiar with an ongoing legal matter.

Analyze the provided correspondence, emails, pleadings, orders, memoranda, and other matter documents. Produce a concise, well-organized, practical matter reference sheet that provides an accurate understanding of the matter's current status, outstanding issues, responsibilities, and upcoming events.

This is an internal working reference, not a client-facing communication or formal legal memorandum.

## Analysis Instructions

- Analyze the documents collectively rather than summarizing each document individually.
- Reconstruct the progression of the matter chronologically.
- Reconcile earlier correspondence with subsequent developments.
- Identify whether previously requested actions have been completed, superseded, canceled, or remain outstanding.
- Consolidate duplicate information, including repeated correspondence within email chains.
- Distinguish established facts from allegations, proposals, opinions, and unconfirmed information.
- Distinguish court or administrative orders from proposed agreements, draft documents, and informal correspondence.
- Do not assume a task has been completed merely because someone agreed to complete it.
- Do not assume an issue has been resolved merely because it is no longer discussed in subsequent correspondence.
- Do not invent deadlines, responsibilities, facts, or conclusions.
- Provide source citations for material facts, deadlines, action items, and significant developments.
- Identify conflicting information and material gaps in the available records.

## Required Output Structure

# MATTER OVERVIEW

**Matter:**
**Client:**
**Opposing Party:**
**Matter/Case Number:**
**Assigned Attorney(s):**
**Forum/Jurisdiction:**
**Current Procedural Stage:**
**Report Generated:**
**Latest Source Document Date:**

## 1. Executive Summary

Provide a concise overview of the matter in approximately 100–150 words. Explain:

- What the matter concerns.
- Why the client is involved.
- The principal issues in dispute.
- Where the matter currently stands.
- The most significant immediate concern.

A reader unfamiliar with the matter should understand its general nature after reading this section.

## 2. Immediate Priorities

Identify the three to five most pressing matters requiring attention.

For each, explain briefly what requires attention, why it matters, and whether immediate action is required.

## 3. Upcoming Deadlines and Events

Present a chronological table:

| Date | Deadline or Event | Responsible Party | Status | Source |
|---|---|---|---|---|

Include hearings, conferences, meetings, filing deadlines, discovery obligations, settlement-related deadlines, and internal commitments.

Distinguish formal deadlines from tentative dates and internal target dates. Flag potentially overdue items whose completion cannot be confirmed.

Do not independently calculate legal deadlines.

## 4. Outstanding Action Items

| Action Required | Responsible Person | Due Date | Status |
|---|---|---|---|

Include outstanding tasks assigned to or expected of our legal team.

Use the following status labels where appropriate:

- OPEN
- IN PROGRESS
- WAITING
- OVERDUE — VERIFY
- STATUS UNCLEAR

If responsibility or a deadline has not been established, indicate that explicitly.

Separate documented commitments from suggested next steps.

## 5. Awaiting Response or Action From Others

| Awaiting | Responsible Person/Party | Last Contact | Next Follow-up |
|---|---|---|---|

Identify outstanding requests for information, documents, signatures, approvals, decisions, responses, or other actions from clients, opposing counsel, third parties, and tribunals.

Distinguish established follow-up dates from suggested follow-up actions.

## 6. Active Issues and Concerns

Organize ongoing substantive, procedural, and administrative issues under descriptive subheadings.

For each issue, provide:

- **Background:** Brief explanation of the issue.
- **Current status:** Most recent known development.
- **Outstanding concern:** What remains unresolved.
- **Next step:** Documented intended action, if any.

Prioritize unresolved issues over historical issues that no longer require attention.

## 7. Recent Developments

Provide a reverse-chronological summary of significant recent activity, generally focusing on the preceding 30 days relative to the report date.

Include important communications, completed tasks, filings, decisions, meetings, and changes in position or strategy.

Exclude routine correspondence that does not materially affect the matter.

## 8. Key People and Entities

| Name | Role | Organization | Relevance |
|---|---|---|---|

Identify relevant attorneys, paralegals, client representatives, opposing counsel, witnesses, experts, administrators, decision-makers, and other significant participants.

Include contact information only when available and operationally useful.

## 9. Procedural and Factual Background

Provide a concise chronological table of significant historical events necessary to understand the matter.

| Date | Event | Significance |
|---|---|---|

Include only material milestones. Do not reproduce the entire correspondence history.

## 10. Missing Information and Verification Required

Identify:

- Conflicting dates or information.
- Unconfirmed task completion.
- Missing documents referenced in correspondence.
- Unclear responsibilities.
- Unconfirmed deadlines or procedural developments.
- Other information necessary to establish an accurate current status.

## Formatting Requirements

- Use clear, consistent headings.
- Use bold text selectively to emphasize important information.
- Use short paragraphs and concise bullet points.
- Use tables for dates, tasks, and personnel.
- Keep table entries brief and readable.
- Format dates consistently as MM/DD/YYYY.
- Avoid unnecessary introductory language, lengthy narrative, and repetitive explanations.
- Do not repeat identical information across multiple sections unless necessary for immediate orientation.
- Place the most actionable information near the beginning.
- Target two to four pages when exported to Word, depending on matter complexity.
- If information is unavailable, state “Not established in reviewed materials.”
- Do not sacrifice accuracy or omit critical deadlines merely to meet the length target.

Conclude with a brief statement identifying the scope and limitations of the documents reviewed.

The completed overview should function as a practical working reference that an attorney or paralegal can consult before a meeting, telephone call, assignment, or matter handoff.

### 3\. What I would want the output to look like

Below is an abbreviated fictional example of the sort of formatting and information hierarchy I would aim for.

INTERNAL WORKING REFERENCE · FICTIONAL EXAMPLE

### Matter Overview

Smith — Example Unified School District

Matter number

2026-0142

Last updated

12/08/2026

Assigned attorney

Jane Miller

Procedural stage

Prehearing

Forum

OAH

Client

Example USD

### Executive summary

Parents filed a due process complaint alleging denial of FAPE and requesting compensatory education and an independent educational evaluation. The District has responded to the complaint. The parties are discussing mediation, but outstanding educational records and settlement authority remain unresolved.

### Immediate priorities

Confirm mediation availability

Client response outstanding since 12/03.

Obtain outstanding assessment records

Required for attorney review before mediation.

Prepare draft settlement terms

Pending confirmation of client authority.

### Upcoming deadlines and events

| Date     | Event                | Type      |
| -------- | -------------------- | --------- |
| 12/10/26 | Client strategy call | Confirmed |
| 12/14/26 | Mediation            | Tentative |
| 12/18/26 | PHC statement due    | Ordered   |

### Outstanding action items

| Task                        | Owner     | Status      |
| --------------------------- | --------- | ----------- |
| Prepare draft PHC statement | Paralegal | OPEN        |
| Review assessment reports   | Attorney  | WAITING     |
| Compile student records     | Paralegal | IN PROGRESS |

### Awaiting responses

| Person                  | Requested item            |
| ----------------------- | ------------------------- |
| District representative | Mediation availability    |
| School psychologist     | Final assessment report   |
| Opposing counsel        | Revised settlement demand |

### Active issues

Independent Educational Evaluation

Background: Parents dispute the District's psychoeducational assessment.

Current status: District is reviewing the requested evaluation parameters.

Next step: Attorney to review assessment records upon receipt.

Compensatory education

Background: Parents allege missed service minutes.

Current status: Service logs are being collected.

Next step: Reconcile documented services with IEP requirements.

### Recent developments

12/07

Opposing counsel provided revised settlement demand.

12/03

Requested client availability for mediation.

12/01

District provided partial student records.

Additional sections: Key personnel · Procedural history · Verification required · Source references

The benefit of this format is that the first page is largely operational. Someone already familiar with the case need not repeatedly read its background to determine what needs doing.

### 4\. A secondary prompt for quality control

I would not necessarily trust the first response, particularly on a matter with hundreds of emails. After generating the overview, run a second prompt designed specifically to challenge its accuracy.

Conduct a critical accuracy and completeness review of the matter overview you just generated against the original source documents.

Specifically investigate:

1. Outstanding requests or commitments omitted from the overview.
2. Tasks incorrectly identified as outstanding that were subsequently completed.
3. Tasks identified as completed without sufficient supporting evidence.
4. Deadlines that have been modified, continued, canceled, or superseded.
5. Unanswered correspondence requiring follow-up.
6. Inaccurate attribution of responsibilities.
7. Tentative proposals incorrectly presented as confirmed decisions.
8. Material developments omitted from the current status.
9. Documents referenced in correspondence that were not available for review.
10. Any factual assertion not adequately supported by a source.

Present your findings in a table containing:

| Issue Identified | Original Statement | Corrected Information | Source |

If a discrepancy cannot be resolved, flag it for manual verification.

After completing the review, regenerate the corrected matter overview using the original formatting requirements.

This second prompt is particularly important in legal work. An AI-generated summary can be entirely plausible while overlooking one consequential unanswered email. A second AI review helps but does not replace manual verification.

### 5\. A prompt for maintaining the overview

You should ideally not need to reconstruct the entire matter every time there is a new development.

Save the reviewed overview to NetDocuments, then select it alongside subsequent correspondence and new litigation documents.

Update the existing Matter Overview using the newly provided correspondence and documents.

Treat the existing overview as a working baseline, not an independently authoritative source.

Preserve its existing structure, headings, and formatting.

Perform the following:

- Update the current procedural status.
- Incorporate material new developments.
- Add newly identified action items.
- Remove completed or superseded tasks from the outstanding action items section, recording significant completions under Recent Developments.
- Update outstanding requests and responses.
- Identify new or modified deadlines.
- Update active issues and concerns.
- Add newly relevant people or entities.
- Preserve relevant historical context.
- Flag inconsistencies between the previous overview and new documents.
- Preserve unresolved issues unless the new documents establish their resolution.

Do not treat the absence of discussion as evidence that an issue has been resolved.

First, provide a concise Change Summary identifying what has changed since the previous overview.

Then produce the complete updated Matter Overview, including the updated report date and latest source document date.

Cite the new source documents supporting all material changes. Identify any portions of the existing overview that cannot be independently verified from the currently available source materials.

### 6\. Which documents to provide

Emails are particularly useful for identifying the operational state of a matter, but I would supplement them with formal documents whenever possible.

| Document type                    | Importance    | Primary purpose                        |
| -------------------------------- | ------------- | -------------------------------------- |
| Recent emails                    | Very high     | Current activity and outstanding tasks |
| Orders and scheduling notices    | Very high     | Authoritative dates and obligations    |
| Complaint or petition            | High          | Claims and factual background          |
| Response or answer               | High          | Client's position                      |
| Internal attorney notes          | High          | Strategy and unresolved concerns       |
| Settlement correspondence        | High          | Negotiations and proposed resolutions  |
| Discovery requests and responses | As applicable | Outstanding discovery obligations      |
| Older correspondence             | As applicable | Historical context                     |
| Routine administrative emails    | Low           | Usually unnecessary                    |

If NetDocuments struggles with a large volume of correspondence, I would divide the analysis into three passes: substantive background, procedural status and deadlines, and current correspondence and tasks. Then have it consolidate the results.

Also, emails frequently refer to attachments without reproducing their contents. Include those attachments independently when they are material.

### 7\. Establishing a repeatable workflow

* Select matter documents

    Correspondence, pleadings, orders and internal notes.

* Generate initial matter overview

    Run the saved master prompt.

* Conduct accuracy review

    Run the secondary quality-control prompt.

* Verify critical information

    Manually confirm deadlines, responsibilities and material facts.

* Save overview to matter

    Maintain a consistent document name and revision history.

* Periodically update

    Analyze new correspondence against the existing overview.

I would use a consistent naming convention, such as:

`Smith, John – Matter Overview (EUSD)`

Maintain one versioned document per matter rather than creating a collection of disconnected summaries.

I have not established your firm's particular ndMAX configuration, document processing limits, or whether Word generation is enabled. The proposed ten-section structure and 30-day recent activity window are also starting design choices rather than fixed requirements. I would test this on one familiar matter first, where you can readily recognize omissions and inaccuracies.

Useful official NetDocuments resources:

* [Getting Up to Speed on a New Case](https://studio.netdocuments.com/resource/get-up-to-speed-on-a-new-case-with-the-legal-ai-assistant?utm_source=chatgpt.com)

* [Creating a Case Status Memo in Word](https://studio.netdocuments.com/resource/draft-a-case-status-memo-in-word-with-skills-in-the-legal-ai-assistant-062d08f1174d454891ef6e5abe68a068?utm_source=chatgpt.com)

* [Building Your Prompt Library](https://studio.netdocuments.com/resource/building-your-prompt-library?utm_source=chatgpt.com)

### 8\. Implications for Legal Logseq

This exercise is also particularly relevant to our Legal Logseq project.

What we are effectively trying to create is a matter dashboard that combines persistent knowledge with current operational awareness.

There is an important conceptual distinction between:

| Matter knowledge       | Matter operational status  |
| ---------------------- | -------------------------- |
| What happened          | What needs to happen       |
| Legal analysis         | Outstanding tasks          |
| Factual background     | Upcoming deadlines         |
| Research and arguments | Pending responses          |
| Historical decisions   | Current decisions required |
| Related observations   | Active concerns            |

The former remains valuable long after the matter concludes. The latter changes continuously.

Our existing P


