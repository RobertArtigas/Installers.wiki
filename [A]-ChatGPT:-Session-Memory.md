# Session Memory Preservation and Restoration Framework

## Purpose

This document provides a structured method for preserving session-level memory preferences to disk at the end of a session and restoring them at the beginning of a new session. The objective is to allow project-specific configurations and preferences to be reused consistently across sessions.

---

## Part I — Saving Current Memory Preferences to Disk

### Step 1: Compile Active Preferences

At the end of your session, explicitly request a structured summary of all active memory items and standing instructions. Use a command such as:

Summarize all stored persistent preferences and current session-specific rules in structured form suitable for saving to disk.

Ensure the summary includes:

- Formatting requirements
- Tone requirements
- Output constraints
- File-generation rules
- Project-specific definitions
- Any standing instructions previously saved to memory

### Step 2: Name the Memory Profile

Select a unique project-specific name, such as:

- Project_A_Memory_Profile
- Fiscal_Framework_Model_Preferences
- Employment_Data_Project_Config

This name will act as the identifier for restoring preferences later.

### Step 3: Generate a Disk File

Request:

Create an .MD file containing these memory preferences. Name the file: <Chosen_Profile_Name>_Memory_v1.md

The file should contain:

- Project Name
- Date of Creation
- Memory Items (clearly structured)
- Any standing formatting or structural rules
- Version number

Download and store this file locally in a dedicated project directory.

### Step 4: Version Control

When preferences evolve:

- Increment version number
- Update date
- Save as <Chosen_Profile_Name>_Memory_v2.md (and so on)

Maintain only one active version per project to avoid ambiguity.

---

## Part II — Restoring Memory Preferences from Disk

At the start of a new session:

### Step 1: Upload the Saved Memory File

Upload the appropriate:

<Chosen_Profile_Name>_Memory_vX.md

file into the new session.

### Step 2: Restore Preferences Explicitly

Issue the instruction:

Load these preferences into persistent memory for this session and confirm.

The system will:

1. Parse the file.
2. Confirm recognized preference items.
3. Store them into persistent memory for the current session.

### Step 3: Verification

After loading, request:

Summarize active memory.

Confirm that:

- Formatting constraints are active.
- Project-specific rules are active.
- File output conventions are active.

---

## Recommended Directory Structure

Project Root/
    Memory/
        Project_A_Memory_v1.md
        Project_A_Memory_v2.md
    Outputs/
        Documents/
        Data_Exports/

This prevents cross-project contamination of preferences.

---

## Best Practice Workflow

1. Start Session
2. Upload project memory file
3. Restore preferences
4. Work normally
5. Update preferences if needed
6. Save new version to disk
7. Download before reset

---

## Important Notes

- Memory is not automatically preserved across resets.
- Preferences must be explicitly restored.
- Use versioning to prevent conflicts.
- Never rely solely on conversational continuity.

This framework allows clean separation of configurations for multiple concurrent projects.

---

<!--
Version: 1
Date: 2026-02-19
File Name: Session_Memory_Save_Restore_Instructions_v1.md

Complete Exact Prompt:

Give me a set of instructions to save current memory preferences to disk with a name after I am done with a session and to restore memory with this named disk file when I start a session, so I can preserve preferences for different projects. Create an MD file for download
-->

##

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) -->
[Wiki](https://github.com/RobertArtigas/Installers/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
