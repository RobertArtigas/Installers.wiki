# How We Do Code Review: The Four-Agent Pipeline

## Section 1. Purpose

This document sets out a structured review process for code changes completed within a software development workflow. The process is designed to ensure that no code proceeds to human testing until it has passed a defined sequence of automated review stages. Its purpose is to improve completeness, consistency, security, and technical reliability before manual validation begins.

## Section 2. General Principle

All completed code changes shall be submitted to `/pipeline`, an internal skill that applies a four-agent review sequence prior to human review. The process is intended to ensure that the human tester evaluates code only after the code has been built, verified for completion, reviewed for quality, examined for security issues, and assessed for traceable defects.

## Section 3. Order of Review

The pipeline shall operate in two stages.

First, a single preliminary gate shall be applied.

Second, if the preliminary gate is satisfied, three additional review gates shall proceed in parallel.

| Stage | Agent | Order of Operation | Function | Blocking Effect |
| :-- | :-- | :-- | :-- | :-- |
| Preliminary Gate | Verifier | First; must pass before subsequent review | Confirms build integrity and implementation completeness | Stops the pipeline if not passed |
| Parallel Gate | Code Reviewer | Runs after Verifier passes | Assesses code quality and conformity with conventions | May return blocking findings |
| Parallel Gate | Security Auditor | Runs after Verifier passes | Assesses security risks and vulnerability exposure | May return blocking findings |
| Parallel Gate | Debugger | Runs after Verifier passes | Assesses traceable defects and failure conditions | May return blocking findings |

## Section 4. Preliminary Gate: Verifier

### 4.1 Function

The Verifier shall be the initial and mandatory gate in the pipeline.

### 4.2 Scope of Review

The Verifier shall:

1. build the project;
2. confirm that the implementation is complete;
3. confirm that required files exist;
4. confirm that the delivered code corresponds to the intended plan; and
5. identify whether any portion of the work remains incomplete or partially implemented.

### 4.3 Effect of Failure

If the Verifier determines that the build fails or that the implementation is incomplete, the pipeline shall terminate at that point. No subsequent review shall be conducted until the identified deficiencies have been corrected.

## Section 5. Parallel Review Gates

Upon successful completion of the Verifier stage, the following agents shall operate in parallel.

### 5.1 Code Reviewer

The Code Reviewer shall evaluate the general quality of the code and its consistency with established development practices.

The Code Reviewer shall examine, at minimum:

1. naming;
2. code patterns;
3. duplication;
4. internal consistency; and
5. compliance with codebase conventions.

The Code Reviewer shall produce:

1. a numerical score on a scale from 0 to 100; and
2. findings classified as MAJOR, MINOR, or NIT.

### 5.2 Security Auditor

The Security Auditor shall evaluate the code for material security risks.

The Security Auditor shall review for:

1. OWASP Top 10 categories of vulnerability;
2. injection risks;
3. cross-site scripting;
4. path traversal; and
5. architecture-specific security risks relevant to the implementation.

The Security Auditor shall classify findings as CRITICAL, HIGH, MEDIUM, or LOW.

### 5.3 Debugger

The Debugger shall evaluate the code for traceable defects and operational weaknesses.

The Debugger shall review for:

1. null reference conditions;
2. race conditions;
3. logic errors;
4. initialization defects; and
5. edge-case failures.

The Debugger shall report only those issues that can be traced through the code path. Speculative or unsupported concerns shall not be treated as findings.

## Section 6. Threshold for Blocking Findings

The following findings shall be treated as blocking:

| Agent | Blocking Threshold |
| :-- | :-- |
| Code Reviewer | MAJOR findings |
| Security Auditor | HIGH or CRITICAL findings |
| Debugger | HIGH or CRITICAL findings |
| Verifier | Any failure to build or any material incompleteness |

Any blocking finding shall prevent the code change from advancing to human testing.

## Section 7. Remediation and Re-Submission

Where a blocking finding is issued by any agent, the code change shall be returned for correction together with agent-specific remediation instructions.

Following correction, the code change shall be re-submitted to the pipeline in full.

The pipeline shall repeat until all four agents return non-blocking outcomes.

## Section 8. Agent Access and Context

All four agents operate as Claude Opus subagents and shall have access to the following resources for purposes of review:

| Resource | Scope of Access | Purpose |
| :-- | :-- | :-- |
| Codebase | Full | Review of implementation, patterns, and behavior |
| Build System | Full | Verification of successful build and execution integrity |
| Project Kanban Board | Contextual | Review against task scope, intended plan, and implementation status |

## Section 9. Recording of Outcomes

Each agent shall generate a structured verdict. That verdict shall be saved to the relevant task record.

The user interface shall display review badges corresponding to the following categories:

| Badge | Meaning |
| :-- | :-- |
| Build | Verifier status |
| Quality | Code Reviewer status |
| Security | Security Auditor status |
| Debug | Debugger status |

The display of these badges is intended to permit immediate identification of review status across the complete automated process.

## Section 10. Role of Human Testing

Human testing shall occur only after the code change has passed the full four-agent pipeline.

At that stage, manual review is not intended to replicate the automated process. Its function is to confirm that the implementation behaves as intended in practice, including alignment with expected requirements, operational behavior, and user-facing outcomes.

## Section 11. Institutional Effect

The practical result of this process is that code reaching manual testing has already undergone:

1. successful build validation;
2. completeness verification;
3. quality review;
4. security review; and
5. proactive debugging.

This structure reduces the likelihood that manual testers will be required to identify obvious implementation failures that should have been resolved during automated review.

<!--
## Appendix

Version: 1
Date of Document Creation: 2026-03-19
File Name: how_we_do_code_review_4_agent_pipeline_v1.md

Exact Prompt Preserved As Entered:
Take result and Maintain a neutral, institutional tone throughout.

The structure must be internally coherent, logically layered, and suitable for adaptation into constitutional or statutory law.



Use only raw GitHub-Flavored Markdown pipe tables with alignment rows.
No conversion tools. Do not use any triple backticks, code fences, or fenced blocks.
No ASCII tables. Do not use raw HTML blocks and Pandoc extensions.
Output must be plain Markdown only. Write the .md file as plain text.

If you do a search for facts or data, list all the sources in a section. If there are any sources with links, create a second section showing the sources and the links. If there are no sources with links do not output that section.

Maintain a neutral analytical tone.
Keep the structure clean, consistent, and durable.

Include the complete exact prompt preserved as entered without truncating the prompt inside an appendix. Wrap the appendix section in a comment block so it does not render in Markdown. 

Before the exact prompt, in the appendix, create a versioning system with an integer version number, date of document creation, and file name with the version number appended to the file name to keep track of documents. If the file version number does not exist for this specific file, start at 1. If you run into a version number in a document, update the version for this file by adding 1, update the date to today's date, and update the file name by appending the new version number to the document. Put the version information only in the hidden appendix.

Create an .MD file with the internal file name to download.
-->

##

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) -->
[Wiki](https://github.com/RobertArtigas/Installers/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
