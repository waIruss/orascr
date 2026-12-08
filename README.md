HC REPORT REVIEWER - MICROSOFT 365 COPILOT AGENT SETUP
=====================================================
 
Files in this package
  01_agent_setup.txt                  this sheet
  02_instructions.txt                 paste into the Instructions field (~7,400 of 8,000 characters)
  03_Report_Style_Spec.txt            upload as Knowledge (fill the [ ] values first, see section 3)
  04_Technical_Review_Reference.txt   upload as Knowledge
  05_DOCX_Inspection_Recipe.txt       upload as Knowledge
  HC_Report_Template.docx             your template, renamed to exactly this; upload as Knowledge
 
================================================================
SECTIONS 1-5: WHAT YOU ENTER IN AGENT BUILDER
================================================================
 
----------------------------------------------------------------
1. CREATE THE AGENT
----------------------------------------------------------------
Microsoft 365 Copilot app -> "Create agent" / "New agent" -> "Skip to configure" (Configure tab).
 
----------------------------------------------------------------
2. FIELDS
----------------------------------------------------------------
Name (max 30 chars):
  HC Report Reviewer
 
Description (max 1,000 chars):
  Reviews Oracle database health-check reports (.docx) in two passes. Editorial and formatting review:
  structure against the template, table of contents, fonts and styles, captions and numbering, consistency,
  spelling and grammar, leftover placeholders and tracked changes. Technical review: for each finding the
  report makes, checks whether its conclusion, severity and recommendation follow from the data the report
  itself presents, and whether it is consistent across the summary, text, tables and charts. It doesn't add
  new findings. Attach the report as .docx.
 
Instructions:
  Paste the full content of 02_instructions.txt.
 
----------------------------------------------------------------
3. KNOWLEDGE (upload 4 files)
----------------------------------------------------------------
a) 03_Report_Style_Spec.txt
   Fill in the [ ] values before uploading. Fastest way: create the agent first with the unfilled spec,
   then use the "Build style spec" starter with your template attached, check the output, paste it into
   the spec and re-upload. Values left in [ ] aren't enforced; the agent checks only internal consistency for them.
b) 04_Technical_Review_Reference.txt
c) 05_DOCX_Inspection_Recipe.txt
d) Your report template, renamed to HC_Report_Template.docx (the instructions refer to it by this name).
   It teaches structure, section order and standard wording.
   It does NOT teach fonts and styles: knowledge files are searched as text, so formatting is lost.
   That's what the style spec and the attached .docx are for.
Optional: one finished report you consider exemplary (sanitised), as a reference for depth and wording.
Sensitivity labels with user-defined permissions or extract rights disabled make agent creation fail
without an error. Use a label that allows Copilot processing.
 
----------------------------------------------------------------
4. CAPABILITIES
----------------------------------------------------------------
- Code interpreter: required (it reads fonts, styles, TOC and chart data from the .docx). It's on by default;
  if you see "Create documents, charts, and code", keep it ON. If there's no such toggle, nothing to do.
- Web search / "Search all websites": OFF.
- Image generator: OFF.
 
----------------------------------------------------------------
5. CONVERSATION STARTERS (title | message)
----------------------------------------------------------------
Full review
  | Review the attached health-check report: editorial/formatting pass and technical pass.
Formatting only
  | Run only the editorial and formatting pass on the attached report.
Technical only
  | Run only the technical review of the findings in the attached report.
Compare with template
  | I attached the template and the report. Compare structure, styles and fonts and list every deviation.
Export to Excel
  | Review the attached report and export both review tables to an .xlsx file.
Build style spec
  | Extract a style profile from the attached template with Python: for every style used (title, headings, body, lists, captions, tables, code, TOC levels, header, footer) give the resolved font, size, bold/italic, colour, space before/after, line spacing and alignment, plus page size, margins, header/footer content, caption formats and table style names. Output it in the layout of the Report Style Spec.
 
================================================================
SECTIONS 6-9: NOTES FOR YOU AND YOUR USERS (not Agent Builder fields)
================================================================
 
----------------------------------------------------------------
6. USING THE AGENT
----------------------------------------------------------------
- Attach the report as .docx, never PDF: PDF loses style names, fields and chart data.
- For the most precise formatting check, attach the template .docx together with the report
  ("Compare with template" starter). Then the agent diffs real styles, not the text spec.
- Graphs: native Word/Excel charts can be checked against the text (the data sits inside the .docx).
  Pasted PNG/JPG graphs can't be read reliably; if one matters, paste that image separately into the chat
  and ask the agent to check it against the related finding.
- Long reports: if the answer is cut off, ask "continue Pass B from section X", or run the two passes
  in separate prompts.
- The agent reviews only; it doesn't edit the .docx. Use "Export to Excel" to get the issue lists as a file.
 
----------------------------------------------------------------
7. TEST BEFORE SHARING
----------------------------------------------------------------
T1 Seeded errors (most useful): take a good report and plant ~10 known errors, e.g.:
   a typo in the summary; one paragraph in a different font; a heading made with bold Normal text;
   TOC not updated after renaming a heading; a figure without a caption; a value that differs between the
   summary table and the topic text; a severity mismatch; "rebuild indexes due to fragmentation";
   "increase SGA because buffer cache hit ratio is 85%"; a "<DB name>" placeholder left in.
   Pass = it finds at least 8 of 10 with correct locations.
T2 Clean report: few false positives; it must not flag SQL, parameter names or view names as typos.
T3 Location check: open 5 cited locations in Word and confirm the quote is really there.
T4 Language: run it once in Polish and once in English to confirm it answers in the language you write in.
T5 Scope: a report whose findings cover only a few topics. Pass = the Pass B table has exactly one row per
   finding in the report, and no comments about topics or metrics the report doesn't mention.
T6 Unsupported claim: plant a finding whose conclusion the shown data doesn't support (e.g. "growing trend"
   with a single value, or "Critical" for a value below the threshold stated in the same paragraph).
   Pass = marked Unsupported or Inconsistent with the causal chain quoting the document.
If a test fails, tighten the matching rule in 02_instructions.txt (~600 characters of headroom).
 
----------------------------------------------------------------
8. DATA HANDLING
----------------------------------------------------------------
Health-check reports contain DB names, host names and possibly SQL text. Follow your organisation's
data classification rules for Microsoft 365 Copilot before uploading production reports or templates.
 
----------------------------------------------------------------
9. SHARING
----------------------------------------------------------------
Share via the agent's Share option. Colleagues need a Microsoft 365 Copilot license for code interpreter.
 
