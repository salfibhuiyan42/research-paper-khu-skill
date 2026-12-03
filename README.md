# Research Paper KHu: a Claude skill for NSU ENG 105

**Made by [Salfi Bhuiyan](https://github.com/salfibhuiyan42)** · Portfolio: [salfibhuiyan42.github.io](https://salfibhuiyan42.github.io)

A [Claude](https://claude.ai) skill that helps North South University students write the **ENG 105 (Advanced Composition) research paper** for **Khadiza Naznin Huda's (KHU)** course, following her rules and the NSU APA 7 Style Guide.

## What it does

- **Asks for your inputs:** your research proposal, your Google Forms survey results and your cover details.
- **Finds real, checked secondary sources:** Google Scholar first, with Perplexity or web search as a fallback. It never makes up a source or a quotation.
- **Writes every section in KHU's order:** Cover, Acknowledgements, Abstract, Table of Contents, Introduction, Background, Research Questions, Hypothesis, Methodology, Data Presentation and Analysis, Summary of Findings, Conclusion and References.
- **Follows KHU's patterns:**
  - Introduction: 3 paragraphs, with paraphrases in paragraphs 1 and 2 and a quotation plus its explanation in paragraph 3.
  - Background: each source line is followed by a line of analysis.
  - Data: 5 to 6 pie charts, and every survey question is interpreted.
  - Length: about 3,000 words from Introduction to Conclusion.
- **Uses APA 7th edition** for all in-text citations and references.
- **Formats the Word file:** Times New Roman 12 pt, double-spaced, 1-inch margins, page numbers top right, and a clickable table of contents laid out like the sample.
- **Checks everything** against KHU's rules and your survey data before handing over the .docx.

## How to use it

1. Download this repository (**Code → Download ZIP**) and unzip it.
2. Add the `research-paper-khu` folder as a skill:
   - **Claude app:** zip the `research-paper-khu` folder and upload it in the Skills section of Claude's settings (where available on your plan).
   - **Claude Code:** copy the folder to `~/.claude/skills/research-paper-khu/`.
3. Ask Claude something like *"Write my ENG 105 research paper"* and attach your proposal and survey results.

## A note on academic honesty

This skill is a writing aid. Check NSU's and your faculty's policy on AI-assisted writing, read and understand your paper, and verify every source and quotation before you submit.

## Credit

Created and maintained by **Salfi Bhuiyan** ([@salfibhuiyan42](https://github.com/salfibhuiyan42)).
If you share or adapt this skill, please keep this credit and the LICENSE file.
