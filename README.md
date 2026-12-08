REPORT STYLE SPEC - knowledge file for HC Report Reviewer
This file is the authority for formatting and editorial rules.
RULE FOR THE AGENT: a value still shown in [square brackets] is NOT decided yet. Don't enforce it;
check only that the report is internally consistent for that item.
 
HOW TO FILL THIS FILE QUICKLY (for the author, not the agent)
Open the agent, attach the template .docx and use the conversation starter "Build style spec", or send:
"Extract a style profile from the attached template with Python. For every style that is used
(title, headings, body, lists, captions, tables, code, TOC levels, header, footer) give the resolved font,
size, bold/italic, colour, space before/after, line spacing and alignment. Also give page size, margins,
header and footer content, caption formats and table style names. Output it in the layout of the Report Style Spec."
Check the result, paste it into sections 1, 3, 4 and 5 below, and re-upload this file.
 
======================================================================
1. DOCUMENT
======================================================================
Language: [English]          Spelling variant: [British | American]
Page: [A4], [portrait], margins [top/bottom/left/right in cm]
Header content: [e.g. classification label, report title]
Footer content: [e.g. "Page X of Y", version, date]
Title page must contain: [report title, database name(s), environment, report period, version, author, date]
Document properties: Title = [..], Author = [..]
Date format: [YYYY-MM-DD]
Time format: [HH:MM, 24 h, time zone stated as ..]
Number format: decimal separator [.], thousands separator [none | space | ,]
Units: storage [GB | GiB] used consistently; time [ms, s, min, h]; percentages [85% - no space]
Report period wording: [e.g. "Report period: 2026-11-01 - 2026-11-30"]
 
======================================================================
2. REQUIRED SECTIONS (in this order)
======================================================================
[1. Title page
 2. Table of contents
 3. Executive summary
 4. Findings summary (table)
 5. Detailed topics (one Heading 1 or Heading 2 per topic)
 6. Appendix]
 
Each detailed topic must contain, in this order:
[Description | Evidence (metric, value, threshold, time window) | Graph or table (if applicable) | Impact | Recommendation | Priority / Owner]
 
======================================================================
3. STYLES
======================================================================
Style name            Font          Size  Bold  Italic  Colour     Space before/after  Notes
Title                 [ ]           [ ]   [ ]   [ ]     [ ]        [ ]
Heading 1             [ ]           [ ]   [ ]   [ ]     [ ]        [ ]                 numbered [yes|no]
Heading 2             [ ]           [ ]   [ ]   [ ]     [ ]        [ ]
Heading 3             [ ]           [ ]   [ ]   [ ]     [ ]        [ ]
Normal (body text)    [ ]           [ ]   no    no      [ ]        [ ]                 alignment [left|justified]
List Bullet           [ ]           [ ]
List Number           [ ]           [ ]
Caption               [ ]           [ ]
Table text            [ ]           [ ]
Table header row      [ ]           [ ]   [ ]           [ ]        shading [ ]
Code / SQL            [Courier New] [9]                                                  for SQL, commands, parameter listings
TOC 1 / TOC 2 / TOC 3 [ ]           [ ]
Header / Footer       [ ]           [ ]
 
Allowed custom styles: [list]
Not allowed: headings made with direct formatting (bold/size on a Normal paragraph); fonts other than [list];
pasted web styles ("Normal (Web)", "HTML Preformatted") unless listed above.
 
======================================================================
4. TABLES
======================================================================
Table style: [name]; header row repeats on each page [yes]; header shading [colour]
Numbers right-aligned, text left-aligned [yes|no]
Findings summary table columns, in order: [#, Finding, Severity, Topic/Section, Recommendation, Owner]
 
======================================================================
5. FIGURES, GRAPHS AND CAPTIONS
======================================================================
Figure caption: ["Figure N: Description"], placed [below] the figure
Table caption:  ["Table N: Description"], placed [above] the table
Numbering via Word caption fields (SEQ), not typed by hand [yes]
Graphs: [native Word/Excel charts | pasted images]
Every graph must show: metric name, unit, time range (in caption or axis titles), and the threshold line if a threshold is discussed [yes]
Cross-references to figures/tables use Word cross-reference fields [yes]
 
======================================================================
6. SEVERITY AND STATUS LABELS
======================================================================
Allowed severity values: [Critical, High, Medium, Low, Info]
Severity colours: [Critical = .., High = .., Medium = .., Low = ..]
Allowed status values: [OK, Warning, Critical]
The same finding must have the same severity in the summary table and in its topic section.
 
======================================================================
7. TERMINOLOGY (use -> avoid)
======================================================================
Oracle Database 19c   -> Oracle 19, Oracle DB 19C, oracle 19c
Data Guard            -> DataGuard, Dataguard, data guard
RMAN                  -> Rman, rman (except inside commands)
ASM                   -> asm (except inside commands)
AWR / ASH / ADDM      -> lowercase forms
CDB / PDB             -> lowercase forms; "container database" / "pluggable database" when spelled out
Real Application Clusters (RAC) at first use, RAC afterwards
Fast Recovery Area (FRA) at first use, FRA afterwards
SQL_ID, initialization parameter names, view names: [code style | UPPERCASE in body text]
[team-specific terms: ..]
 
======================================================================
8. WORDING RULES
======================================================================
[Recommendations start with a verb ("Increase", "Schedule", "Verify").]
[Use "must" only for mandatory actions; "should" for recommended ones.]
[No first person ("we", "I") | first person plural allowed.]
[Every abbreviation is spelled out at first use, except: SQL, CPU, RAM, I/O, DB.]
[Values always carry units.]
 
======================================================================
9. DRAFT MARKERS (decided rule - always an issue)
======================================================================
"T - " and "D - " at the start of a heading, TOC entry or paragraph are temporary working markers.
They must never appear in a final document. Variants: "T-", "T -", "D-", "D -", with a hyphen, en dash or em dash.
Every occurrence is an issue: category Marker, severity High. Don't treat them as a numbering or naming convention.
 
