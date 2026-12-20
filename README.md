# CanYouSpeakEnglish external data

Full data release authorized by the project owner.

- [Six-level trial catalog](v3/catalog.json): A1–C2, 7205 playable candidate records, including automatic unreviewed selections. Requires a v3 client.
- [Release counts](research/release-report.json) and [editorial status](research/runtime-audit.json).
- All source-matched candidates: [A1–B2](research/candidates.json), [C1–C2](research/advanced-candidates.json).
- All source-row dispositions: [A1–B2](research/full-audit.json), [C1–C2](research/advanced-audit.json).
- [Existing v1 catalog](v1/catalog.json): 304 individually reviewed records; existing worlds continue using this endpoint.
- Source data and lexical material retain the attributions and licenses in [CREDITS](CREDITS.md). C1/C2 adaptations: CC BY-SA 4.0.

## Keyword hints and explanation examples

[v4 catalog](v4/catalog.json) provides variable-length keyword cues for all 7,175 active records. Unreviewed automatic cues are withheld and displayed as pending review. Only individually authored or sense-rechecked cues are enabled. Explanation examples use individually reviewed overrides where available; all other examples retain the previous prose and are not marked rechecked. See [hint and example audit](research/keyword-hints-audit.json) and [counts](research/keyword-release-report.json). No automatic draft is promoted solely by passing format validation. Existing v3 is retained unchanged. Attribution and licenses remain in [CREDITS](CREDITS.md).

225 explanation examples containing a masked or literal answer were individually rewritten on 2026-10-20. [Repair audit](research/answer-free-examples-audit.json) records previous text, authored bilingual replacements, and reference URLs. Most sense checks use the public-domain Webster's Unabridged Dictionary ([Project Gutenberg](https://www.gutenberg.org/ebooks/29765)); modern senses also use Cambridge Dictionary, Collins, Dictionary.com, and the National Galleries of Scotland. Replacements are authored paraphrases, not dictionary quotations. This targeted repair does not imply that all remaining explanation examples have been reviewed.

A further quality review has authored bilingual replacements for 2,693 records. [Quality audit](research/explanation-quality-audit.json) preserves the prior text, selected sense, references, and replacement. These repairs address incomplete explanations, circular wording, translation errors, and obsolete facts. All 2,380 sense groups in the screened candidate queue have recorded decisions. This is not an exhaustive semantic review of all entries; entries without a recorded decision are not marked reviewed. This is a historical audit of the earlier release.

The December 2026 headword review covers 242 records, including 87 sense changes. Stable IDs identify records across versions. Use the synset column for the current meaning. The keyword audit records prior sense IDs. Earlier example audits describe their respective releases.

The follow-up review revises 324 entries and resolves the seven pending clues. Of 7,205 source rows, 30 exact duplicates within the same level are omitted from v4. See the duplicateOf mapping in the counts report. The original v3 IDs remain unchanged. For display, use the v4 rows, including the current sense and capitalization.
