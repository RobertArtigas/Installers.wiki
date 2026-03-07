# Clarion Language & TXA Reference for AI-Assisted Development

> A practical reference for Clarion developers working with AI coding assistants (Claude, ChatGPT, Copilot, etc.). These are hard-won lessons from building real production applications — things that aren't well-documented anywhere and that AI models consistently get wrong.
>
> **Audience:** Clarion developers using AI tools to generate code, TXA files, or .inc/.clw modules.
>
> **Clarion version:** Clarion 11.x with ABC templates, MSSQL driver, hand-coded MEMBER modules.

---

## Table of Contents

1. [Data Types — The DECIMAL Trap](#1-data-types--the-decimal-trap)
2. [FUNCTION vs PROCEDURE — Getting It Right](#2-function-vs-procedure--getting-it-right)
3. [MAP and MODULE Declarations](#3-map-and-module-declarations)
4. [MEMBER File Scope and Visibility](#4-member-file-scope-and-visibility)
5. [INCLUDE File Patterns](#5-include-file-patterns)
6. [The Column-1 Rule](#6-the-column-1-rule)
7. [CRLF Line Endings — Non-Negotiable](#7-crlf-line-endings--non-negotiable)
8. [TXA Format Reference](#8-txa-format-reference)
9. [TXA Embed Placement and Structure](#9-txa-embed-placement-and-structure)
10. [TXA [END] Counting](#10-txa-end-counting)
11. [Common Built-in Function Gotchas](#11-common-built-in-function-gotchas)
12. [Dictionary and Driver Tips](#12-dictionary-and-driver-tips)
13. [Reserved Words and Name Conflicts](#13-reserved-words-and-name-conflicts)
14. [Patterns That Work](#14-patterns-that-work)

---

## 1. Data Types — The DECIMAL Trap

AI models love to use DECIMAL as a parameter type. Clarion will reject it.

### Rules

| Usage | Allowed? | Example |
|-------|----------|---------|
| DECIMAL as a **value parameter** | **NO** | `PROCEDURE(DECIMAL pValue)` — compile error |
| DECIMAL as a **by-reference parameter** | **YES** | `PROCEDURE(*DECIMAL pValue)` — works |
| DECIMAL as a **return type** | **NO** | `FUNCTION(),DECIMAL` — compile error |
| DECIMAL as a **local variable** | **YES** | `MyVar DECIMAL(15,2)` — works |
| Assign LONG to DECIMAL variable | **YES** | `DecVar = LongFunc()` — valid assignment |
| Pass DECIMAL var to *DECIMAL param | **YES** | `MyProc(DecVar)` — passes by address |

### The Fix

When you need large numeric parameters (e.g., Change Tracking version numbers):

```clarion
! WRONG — will not compile
SyncDB::GetChanges  PROCEDURE(STRING pTable, DECIMAL pVersion)

! RIGHT — pass by reference
SyncDB::GetChanges  PROCEDURE(STRING pTable, *DECIMAL pVersion)

! OR — use LONG if the range fits
SyncDB::GetChanges  PROCEDURE(STRING pTable, LONG pVersion)
```

For return types, use LONG and assign into a DECIMAL variable at the call site:

```clarion
! In the MAP:
GetVersion  FUNCTION(),LONG

! At the call site:
MyDecimalVar = GetVersion()    ! LONG→DECIMAL assignment is valid
```

**Important:** The `*DECIMAL` fix must be applied in **both** the .inc declaration file **and** the PROCEDURE definition in the .clw file. They must match exactly.

---

## 2. FUNCTION vs PROCEDURE — Getting It Right

This is the single most common error AI tools make when generating Clarion MAP declarations.

### The Rule

- **FUNCTION**: Returns a value. Has a return type after the closing parenthesis.
- **PROCEDURE**: Does not return a value (void). No return type.

```clarion
! WRONG — AI often writes this:
  MODULE('MyModule')
    GetValue    PROCEDURE(STRING pKey),STRING    ! WRONG — returns value, should be FUNCTION
    DoWork      FUNCTION(STRING pInput)          ! WRONG — no return type, should be PROCEDURE
  END

! RIGHT:
  MODULE('MyModule')
    GetValue    FUNCTION(STRING pKey),STRING      ! Returns STRING — use FUNCTION
    DoWork      PROCEDURE(STRING pInput)          ! No return — use PROCEDURE
  END
```

### The ,PROC Attribute

If a FUNCTION's return value is sometimes ignored (called like a procedure), add `,PROC`:

```clarion
  MODULE('MyModule')
    LogActivity   FUNCTION(STRING pMsg),LONG,PROC   ! Can call without using return value
  END
```

Without `,PROC`, calling `LogActivity('test')` without capturing the return value gives: **"Calling function as procedure"**.

---

## 3. MAP and MODULE Declarations

### MODULE declarations MUST be inside a MAP

```clarion
! WRONG — MODULE outside MAP:
  MODULE('MyModule')
    MyProc PROCEDURE(STRING pX)
  END

  MAP
  END

! RIGHT — MODULE inside MAP:
  MAP
    MODULE('MyModule')
      MyProc PROCEDURE(STRING pX)
    END
  END
```

### MODULE name must match the CLW filename

The MODULE name is the **compiled unit name** — it must match the `.clw` file (without extension):

```clarion
! If the file is called SyncJSON.clw:
  MODULE('SyncJSON')          ! RIGHT — matches filename
    Json::Parse FUNCTION(STRING pJson),LONG
  END

  MODULE('JsonHelpers')       ! WRONG — no file called JsonHelpers.clw
    Json::Parse FUNCTION(STRING pJson),LONG
  END
```

### Include order inside MAP matters

GROUP types used as parameter types in MODULE declarations must be defined **before** the MAP. If you include a MODULE .inc file that references a GROUP type, that type must already be visible:

```clarion
  INCLUDE('SyncTypes.inc'),ONCE    ! Defines GROUP types — BEFORE the MAP

  MAP
    INCLUDE('JsonHelpers.inc'),ONCE  ! Uses only primitive types (STRING, LONG) — safe
    INCLUDE('SyncData.inc'),ONCE     ! References SyncChangeType GROUP — needs SyncTypes.inc above
  END
```

If the include order is wrong, you get a cascade failure: all MEMBER files report **"Expected: PROGRAM PRAGMA"** because the MAP couldn't parse.

---

## 4. MEMBER File Scope and Visibility

### MEMBER files see PROGRAM global data automatically

A `MEMBER('App.clw')` file shares the PROGRAM file's global data section. You do **not** need EXTERNAL declarations:

```clarion
! In PROGRAM global data:
ServerRunning   BYTE(0)

! In a MEMBER file — just use it directly:
  MEMBER('SyncServer.clw')
  CODE
  IF ServerRunning        ! Works — MEMBER sees PROGRAM globals
    DoSomething()
  END
```

**Do NOT do this** (unnecessary and causes "Label duplicated"):
```clarion
! WRONG — don't redeclare with EXTERNAL in MEMBER files:
ServerRunning   BYTE,EXTERNAL    ! Conflicts with the PROGRAM global
```

### MEMBER files do NOT automatically see EQUATEs from other includes

Each MEMBER module (.clw file) is a separate compilation unit. If a procedure in `SyncServer002.clw` uses constants from `SyncTypes.inc`, you need to include it explicitly:

```clarion
  MEMBER('SyncServer.clw')

SyncDB::GetChanges  PROCEDURE(...)
  INCLUDE('SyncTypes.inc'),ONCE    ! Need this for SYNC_ERR_* constants
  CODE
  IF RetCode <> SYNC_ERR_NONE     ! Won't compile without the INCLUDE above
```

### MEMBER statement requires the parent filename

```clarion
! WRONG — bare MEMBER causes "Expected: PROGRAM PRAGMA" at EOF:
  MEMBER

! RIGHT — always specify the parent:
  MEMBER('SyncServer.clw')
```

---

## 5. INCLUDE File Patterns

### MODULE declaration .inc files

No OMIT guards needed. Use `INCLUDE(...),ONCE` at the call site:

```clarion
! File: SyncDataAccess.inc
  MODULE('SyncDataAccess')
    SyncDB::Initialize    FUNCTION(STRING pConnStr),LONG
    SyncDB::Shutdown      PROCEDURE
    SyncDB::IsConnected   FUNCTION(),LONG
  END
```

```clarion
! In the PROGRAM MAP:
  MAP
    INCLUDE('SyncDataAccess.inc'),ONCE
  END
```

### Why OMIT guards don't work in .inc files

The traditional `OMIT('_GUARD_')` pattern is broken in Clarion .inc files:

```clarion
! BROKEN pattern — do NOT use:
  OMIT('_MYFILE_INC_')
_MYFILE_INC_  EQUATE(1)         ! This IS the closing label — OMIT only skips 2 lines!
  MODULE('MyModule')             ! This line IS compiled (not skipped)
    ...
  END
!_MYFILE_INC_                    ! The \ is an ILLEGAL character → compile error
```

The `INCLUDE(...),ONCE` keyword handles duplicate prevention. Don't fight it with OMIT.

### Data declaration .inc files

For data shared across modules, put declarations in an .inc file and INCLUDE it:

```clarion
! File: SyncServerData.inc — at column 1 (critical!)
ServerConfig            LIKE(SyncServerConfigType)
NodeConfig              LIKE(SyncNodeConfigType)
ServerRunning           BYTE(0)
DbConnected             BYTE(0)
```

**Do NOT put inline GROUP...END blocks** in data .inc files included via TXA embeds. They fail to parse. Instead, define the GROUP as a TYPE in a types file and use LIKE:

```clarion
! File: SyncTypes.inc
SyncServerConfigType    GROUP,TYPE
Port                      LONG
BindAddress               STRING(50)
MaxConnections            LONG
                        END

! File: SyncServerData.inc — uses LIKE, not inline GROUP
ServerConfig            LIKE(SyncServerConfigType)
```

---

## 6. The Column-1 Rule

This is critical for TXA embed code and catches everyone by surprise.

### The Problem

Clarion requires data declarations (variables, GROUPs, QUEUEs, FILE structures) to start at **column 1** in the generated .clw output. But the Clarion IDE adds **2 spaces of indentation** to all embed `[SOURCE]` content when generating .clw files.

### The Result

Data declarations placed directly in `%GlobalData` or `%DataSection` embeds get indented 2 spaces in the generated code → **compile error**.

### The Fix

Never put data declarations directly in embed source. Use an INCLUDE file instead:

```
! In the TXA embed:
EMBED %GlobalData
[DEFINITION]
[SOURCE]
PROPERTY:BEGIN
PRIORITY 4000
PROPERTY:END
  INCLUDE('SyncServerData.inc'),ONCE
[END]
```

The `INCLUDE` statement itself can be indented (the 2 spaces are fine for executable statements), but the included file's content expands at column 1 as-is.

### What CAN be indented

- `CODE` statements
- Executable code (IF, LOOP, assignments, function calls)
- `INCLUDE` statements
- Comments

### What MUST be at column 1

- Variable declarations (`MyVar STRING(50)`)
- GROUP/END structures
- QUEUE/END structures
- FILE/END structures
- `MEMBER` statement

---

## 7. CRLF Line Endings — Non-Negotiable

Clarion's compiler requires **CRLF** (`\r\n`) line endings. Files with LF-only (`\n`) endings are read as a single giant line, producing: **"Expected: PROGRAM PRAGMA"**.

### When This Bites You

Any time code is generated by a non-Windows tool:
- AI assistants writing files
- Git with `core.autocrlf=false`
- Node.js/Python scripts generating .clw files
- WSL/Linux tools

### The Fix

After writing any .clw or .inc file from an AI tool or script:

```bash
# Convert LF to CRLF (Unix/Git Bash):
sed -i 's/$/\r/' MyFile.clw

# Or with dos2unix/unix2dos:
unix2dos MyFile.clw

# PowerShell:
(Get-Content MyFile.clw) | Set-Content MyFile.clw
```

### .gitattributes (if using Git)

```
*.clw text eol=crlf
*.inc text eol=crlf
*.txa text eol=crlf
```

---

## 8. TXA Format Reference

The TXA (Text Application) format is how Clarion imports/exports application definitions. AI tools have no training data for this format, so they get it wrong consistently.

### Source Procedure Template

Source procedures go inside an existing `[MODULE]` as `[PROCEDURE]` entries:

```
[PROCEDURE]
NAME ProcedureName
PROTOTYPE '(STRING pParam),LONG'
[COMMON]
FROM ABC Source
MODIFIED '2026/02/24' '10:00:00'
[PROMPTS]
%GenerateOpenClose LONG  (0)
%GenerateSaveRestore LONG  (0)
[EMBED]
EMBED %DataSection
[DEFINITION]
[SOURCE]
PROPERTY:BEGIN
PRIORITY 1300
PROPERTY:END
  INCLUDE('MyProc_Data.inc'),ONCE
[END]
EMBED %ProcessedCode
[DEFINITION]
[SOURCE]
PROPERTY:BEGIN
PRIORITY 5000
PROPERTY:END
  ! Executable code goes here
  RETURN 0
[END]
[END]
```

### Key Rules

| Rule | Detail |
|------|--------|
| **PROTOTYPE placement** | After `NAME`, before `[COMMON]` — **NOT** in `%Prompts` |
| **PROTOTYPE format** | `PROTOTYPE '(params),RETURNTYPE'` or `PROTOTYPE '(params)'` for void |
| **%DataSection** | Variable declarations, PRIORITY 1300 |
| **%ProcessedCode** | Executable code, PRIORITY 5000 |
| **No MEMBER statement** | Source procedures don't need it |
| **[END] counting** | Each EMBED block needs `[END]`; final `[END]` closes the procedure |

### Global Embeds

Global embeds belong in the `[PROGRAM]` section:

```
[PROGRAM]
[COMMON]
FROM ABC ABC
[EMBED]
EMBED %AfterGlobalIncludes
[DEFINITION]
[SOURCE]
PROPERTY:BEGIN
PRIORITY 4000
PROPERTY:END
  INCLUDE('SyncTypes.inc'),ONCE
[END]
EMBED %GlobalMap
[DEFINITION]
[SOURCE]
PROPERTY:BEGIN
PRIORITY 4000
PROPERTY:END
  INCLUDE('SyncDataAccess.inc'),ONCE
  INCLUDE('SyncAPI.inc'),ONCE
[END]
EMBED %GlobalData
[DEFINITION]
[SOURCE]
PROPERTY:BEGIN
PRIORITY 4000
PROPERTY:END
  INCLUDE('SyncServerData.inc'),ONCE
[END]
[END]
```

### Which Global Embed to Use

| Embed | Fires Where | Use For |
|-------|------------|---------|
| `%AfterGlobalIncludes` | **Before** the MAP | Type definitions (GROUP,TYPE), EQUATEs, INCLUDE of type .inc files |
| `%GlobalMap` | **Inside** the MAP | MODULE declarations, INCLUDE of .inc files with MODULE blocks |
| `%GlobalData` | **After** the MAP | Global variable declarations (via INCLUDE of data .inc files) |
| `%CustomGlobalDeclarations` | **Nowhere** (broken) | Do NOT use — does not generate into output |

---

## 9. TXA Embed Placement and Structure

### Where [EMBED] Goes in a Procedure

The `[EMBED]` section goes in the prompts area, **BEFORE** `[ADDITION]` blocks and **BEFORE** `[WINDOW]`:

```
[PROCEDURE]
NAME MyBrowse
[COMMON]
...
[PROMPTS]
%ButtonAction LONG  (...)
...
[EMBED]                          ← HERE: after prompts, before [ADDITION]
EMBED %BrowserMethodCodeSection
...
[END]
[ADDITION]                       ← AFTER embeds
...
[WINDOW]                         ← AFTER additions
...
```

### Browse Embeds (BrowseBox methods)

Three levels of `[INSTANCES]`:

```
[EMBED]
EMBED %BrowserMethodCodeSection
[INSTANCES]
WHEN '1'                         ← BrowseBox instance number
[INSTANCES]
WHEN 'SetQueueRecord'            ← Method name
[INSTANCES]
WHEN '()'                        ← Method prototype
[DEFINITION]
[SOURCE]
PROPERTY:BEGIN
PRIORITY 5500
PROPERTY:END
  ! Your code here
[END]
[END]
[END]
[END]
[END]
```

**5 [END]s:** DEFINITION, WHEN '()', WHEN 'SetQueueRecord', WHEN '1', [EMBED]

### Window/Form Embeds (WindowManager methods)

Two levels of `[INSTANCES]`:

```
[EMBED]
EMBED %WindowManagerMethodCodeSection
[INSTANCES]
WHEN 'TakeAccepted'              ← Method name
[INSTANCES]
WHEN '(),BYTE'                   ← Method prototype (TakeAccepted returns BYTE)
[DEFINITION]
[SOURCE]
PROPERTY:BEGIN
PRIORITY 4100
PROPERTY:END
  ! Your code here
[END]
[END]
[END]
[END]
```

**4 [END]s:** DEFINITION, WHEN '(),BYTE', WHEN 'TakeAccepted', [EMBED]

### Multiple Methods in One EMBED Block (CRITICAL)

When a procedure has embeds in multiple methods (e.g., Init AND Kill), they are **siblings** under ONE `EMBED` heading. Do NOT repeat the EMBED heading — that creates orphaned embeds:

```
! WRONG — repeated EMBED heading creates orphans:
[EMBED]
EMBED %WindowManagerMethodCodeSection
[INSTANCES]
WHEN 'Init'
...
[END]
[END]
[EMBED]                          ← WRONG — second [EMBED] block
EMBED %WindowManagerMethodCodeSection
[INSTANCES]
WHEN 'Kill'
...

! RIGHT — siblings under one EMBED heading:
[EMBED]
EMBED %WindowManagerMethodCodeSection
[INSTANCES]
WHEN 'Init'
[INSTANCES]
WHEN '(),BYTE'
[DEFINITION]
[SOURCE]
PROPERTY:BEGIN
PRIORITY 8500
PROPERTY:END
  ! Init code
[END]
[END]
WHEN 'Kill'                      ← Sibling WHEN, not a new EMBED
[INSTANCES]
WHEN '(),BYTE'
[DEFINITION]
[SOURCE]
PROPERTY:BEGIN
PRIORITY 500
PROPERTY:END
  ! Kill code
[END]
[END]
[END]
[END]
```

### Control Event Handling

```
EMBED %ControlEventHandling
[INSTANCES]
WHEN '?MyButton'                 ← Control equate name
[INSTANCES]
WHEN 'Accepted'                  ← Event name
[DEFINITION]
[SOURCE]
PROPERTY:BEGIN
PRIORITY 7300
PROPERTY:END
  ! Handler code
[END]
[END]
```

---

## 10. TXA [END] Counting

The #1 cause of corrupted TXA imports. Count carefully.

### The Rules

1. Each `[INSTANCES]` WHEN level needs its own `[END]`
2. Each `[DEFINITION]`/`[SOURCE]` content block needs one `[END]`
3. The `[EMBED]` section needs one final `[END]`
4. Do NOT add extra `[END]` between procedures in a `[MODULE]`
5. Only the **LAST** procedure in a `[MODULE]` has an extra `[END]` to close the MODULE

### Counting Template

| Embed Type | [END] Count | Structure |
|-----------|-------------|-----------|
| Global embed | 2 | DEFINITION + [EMBED] |
| Window method (1 method) | 4 | DEFINITION + inner INSTANCES + outer INSTANCES + [EMBED] |
| Window method (2+ methods) | 3 + 2 per method | Each method: DEFINITION + inner INSTANCES; then outer INSTANCES + [EMBED] |
| Browse method | 5 | DEFINITION + 3x INSTANCES + [EMBED] |
| Control event | 4 | DEFINITION + 2x INSTANCES + [EMBED] |

---

## 11. Common Built-in Function Gotchas

### GETINI() is a FUNCTION

Must assign the return value — cannot call it as a procedure:

```clarion
! WRONG — calling function as procedure:
GETINI('Server', 'Port', '8080', IniFile)

! RIGHT — assign the return value:
TempStr = GETINI('Server', 'Port', '8080', IniFile)
```

### POWER() does not exist

Clarion has no `POWER()` built-in. For exponential backoff:

```clarion
! WRONG:
Delay = POWER(2, RetryCount)

! RIGHT — use CHOOSE for small ranges:
Delay = CHOOSE(RetryCount+1, 1, 2, 4, 8, 16, 32, 60)
```

### String continuation and line breaks

```clarion
! The | character at END of a code line = line continuation:
SqlText = 'SELECT * FROM ' & |
  'MyTable WHERE ID = ' & MyID

! The | character INSIDE a MESSAGE string = line break (newline):
MESSAGE('Line 1|Line 2|Line 3', 'Title', ICON:Exclamation)
```

---

## 12. Dictionary and Driver Tips

### Use DRIVER('MSSQL'), not DRIVER('ODBC')

The MSSQL driver is Clarion's native SQL Server driver — faster than ODBC. Link with:

```
#pragma link("C%V%mss%X%%L%.lib")
```

In the TXA `[PROJECT]` section:

```
[PROJECT]
#pragma link("C%V%mss%X%%L%.lib")
#compile "MyModule.clw"
```

### Connection strings

Dictionary MSSQL files use `Owner="!glo:ConnectString"` — the `!` prefix means "runtime variable." The variable `glo:ConnectString` is dictionary-generated and separate from any app-level `GLO:ConnectionString` variable.

### Dictionary prefix uniqueness

Table prefixes must be unique across ALL tables in the dictionary. Check before adding new tables. Short prefixes like `sl` or `sc` are likely taken.

---

## 13. Reserved Words and Name Conflicts

### Parameter names that conflict with EQUATEs

Clarion has many pre-defined EQUATEs. Using them as parameter names causes cryptic errors:

```clarion
! WRONG — pKey conflicts with Clarion's built-in KEY equate:
GetValue FUNCTION(STRING pKey),STRING

! RIGHT — use a more specific name:
GetValue FUNCTION(STRING pFieldName),STRING
```

Other common conflicts: `FILE`, `RECORD`, `WINDOW`, `QUEUE`, `GROUP`, `KEY`, `INDEX`.

### QUEUE parameters must be by reference

```clarion
! WRONG:
FillQueue PROCEDURE(QUEUE pQ)

! RIGHT:
FillQueue PROCEDURE(*QUEUE pQ)
```

---

## 14. Patterns That Work

### Hand-Coded MEMBER Module Pattern

For modules with procedures that need parameters and return types (which the ABC Source template doesn't support):

```clarion
! File: MyModule.clw
  MEMBER('MyApp.clw')

! No local MAP needed if procedures are declared in PROGRAM MAP via .inc INCLUDE

MyProc  PROCEDURE(STRING pInput)
RetCode   LONG
  CODE
  RetCode = 0
  ! ... implementation ...
  RETURN RetCode
```

### .inc File for MODULE Declarations

```clarion
! File: MyModule.inc
  MODULE('MyModule')
    MyFunc      FUNCTION(STRING pInput),LONG
    MyFunc2     FUNCTION(STRING pA, *DECIMAL pB),STRING
    MyProc      PROCEDURE(STRING pInput)
    MyLogger    FUNCTION(STRING pMsg),LONG,PROC    ! ,PROC = can ignore return value
  END
```

### Shared Type Definitions

```clarion
! File: MyTypes.inc
MY_CONST_1      EQUATE(1)
MY_CONST_2      EQUATE(2)

MyConfigType    GROUP,TYPE
Port              LONG
Address           STRING(50)
Timeout           LONG
                END
```

Used as:
```clarion
  INCLUDE('MyTypes.inc'),ONCE       ! Before MAP for types
  MAP
    INCLUDE('MyModule.inc'),ONCE    ! Inside MAP for MODULEs
  END
MyConfig    LIKE(MyConfigType)      ! After MAP for data
```

### [CALLS] Section for IDE Call Tree

List procedures called from embed code so the IDE shows them as referenced:

```
[CALLS]
LoadConfiguration
InitializeServer
ShutdownServer
LogStartup
[WINDOW]
```

Without `[CALLS]`, procedures called only from embed source code appear as "unreferenced" in the IDE's application tree.

---

## Tips for AI-Assisted Clarion Development

1. **Always review MAP declarations** — AI models consistently use PROCEDURE where FUNCTION is needed and vice versa.

2. **Check parameter types** — DECIMAL-by-value is the most common AI error. Always verify `*DECIMAL` is used.

3. **Verify .inc file content** — MODULE names must match .clw filenames. Include order matters.

4. **Count [END]s in TXA** — Export a working procedure from the IDE and count its [END]s as a reference before writing new TXA blocks.

5. **Test TXA imports incrementally** — Import, check for orphaned embeds, compile, fix. Don't import 500 lines of TXA blind.

6. **Always convert line endings** — Any file written by an AI tool needs CRLF conversion before the Clarion compiler will accept it.

7. **Use the IDE as truth** — When in doubt about TXA format, create what you want manually in the IDE, then export to TXA and study the output.

---

*This document was compiled during active development of a multi-app Clarion system with SQL Server integration. All issues described were encountered, debugged, and resolved in practice.*

##

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) -->
[Wiki](https://github.com/RobertArtigas/Installers/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
