---
name: editing-obo-ontologies
description: Skills and tools for editing OBO format ontologies, including querying terms, editing single stanzas in large edit files, and following OBO format conventions. Do not use this if the source for the ontology you are editing is not in obo format (e.g. ofn)
---

# OBO Ontology Editing Guide

This skill provides guidance and tools for editing ontologies in OBO format.

## Project Layout Conventions

Most OBO ontologies follow a similar structure:
- Main development file is typically `src/ontology/{ontology}-edit.obo`
- Some projects may have different layouts - check the project's documentation

## Querying Ontology Terms

Use the `obo-grep.pl` script for searching OBO files:

- Look at a specific term by ID:
    - `obo-grep.pl --noheader -r 'id: ONTO:0004177' src/ontology/{ontology}-edit.obo`
- All mentions of an ID:
    - `obo-grep.pl --noheader -r 'ONTO:0004177' src/ontology/{ontology}-edit.obo`
- Search by regex (e.g., all mentions of hand or foot):
    - `obo-grep.pl --noheader -r '(hand|foot)' src/ontology/{ontology}-edit.obo`
- Line number of a stanza, before editing it:
    - `grep -n '^id: ONTO:0004177$' src/ontology/{ontology}-edit.obo`
- Search is much faster than full file reads
- ONLY search the main edit file (usually `src/ontology/{ontology}-edit.obo`)
- DO NOT read entire files; use `obo-grep.pl` to see stanzas and `grep -n` only to get line numbers

## Before Making Edits

- Read the request carefully and make a plan, especially if there is nuance
- If a PMID is mentioned, try to read it using: `aurelian fulltext PMID:NNNNNN`
- This also works for DOIs and URLs for scientific papers (if accessible)
- ALWAYS check proposed parent terms for consistency
- Check project-specific guidelines if available

## Editing Workflow

### Edit the file directly, one stanza at a time

Edit files are often large (Mondo's is 46 MB, 700k lines), so:

- NEVER Read or Write the whole file. Many Read tools refuse files this size anyway.
- Find the stanza's line number: `grep -n '^id: ONTO:NNNNNNN$' src/ontology/{ontology}-edit.obo`
- Read only that stanza, with offset/limit (e.g. offset = line number, limit = 60).
- Edit with an `old_string` that is unique in the whole file. Many lines repeat across stanzas (e.g. the same `is_a: ONTO:0019501 ! parent` in every child), so include a stanza-specific line next to the one you change (the `id:` or `name:` line, or a specific xref). If Edit reports the string is not unique, add context; never use `replace_all` on the edit file.
- Line numbers move after every edit. Run `grep -n` again before the next Read.
- New terms: insert the new stanza after the stanza with the next-lower ID. Normalisation fixes the order anyway.

After the edits, normalise and check the syntax before committing:

- Normalise. In ODK repositories: `make NORM && mv NORM {ontology}-edit.obo` in `src/ontology/`, if the project defines a `NORM` target (in non-TTY contexts run it through the ODK docker image, e.g. with the `odk` skill). This fixes stanza and tag order.
- Check the syntax with `robot convert` (see "Syntax Checking" below).

### Fallback: checkout/checkin

Only use this if your edit tool cannot do a partial read or a targeted string replacement on a large file (some agent harnesses, e.g. Goose or the GitHub Copilot coding agent, may not). Agents that can edit directly should not use it.

- Check out: `obo-checkout.pl src/ontology/{ontology}-edit.obo ONTO:1234567 [OTHER_IDS]`
    - Writes one file per stanza: `terms/ONTO_1234567.obo` (the colon becomes an underscore). Use `-d DIR` before the OBO file to write somewhere other than `terms/`.
    - The last stanza in the file cannot be checked out (the script writes a stanza only when it reaches the next `[` header).
- Edit the files in `terms/`.
- Check in: `obo-checkin.pl src/ontology/{ontology}-edit.obo ONTO:1234567 [OTHER_IDS]`
    - Replaces each named stanza with the file content, rewrites and re-sorts the whole edit file, and deletes the term files (`-p` keeps them, `-n` is a dry run).
    - Instead of IDs you can pass a batch file holding several stanzas separated by blank lines, e.g. `obo-checkin.pl src/ontology/{ontology}-edit.obo terms/my_batch.obo`. Batch files only work with checkin; checkout does not read them.
- Check in right after editing. Checkin writes back the stanza as it was at checkout time plus your edits, so anything that changed that stanza in the edit file in between (a NORM run, a template merge, owltools, another agent) is reverted without an error.
- Normalise and check the syntax as above.

### Scripts Available

This skill includes three scripts:
1. `obo-grep.pl` - Fast searching of OBO files
2. `obo-checkout.pl` - Fallback only: extract stanzas to individual files
3. `obo-checkin.pl` - Fallback only: merge edited stanzas back into the main file

All scripts are available in your PATH when this skill is loaded.

## OBO Format Guidelines

### Basic Structure

- Term ID format: `ONTO:NNNNNNN` (check project conventions for number of digits)
- Each term requires:
  - `id:` - unique identifier
  - `name:` - human-readable label
  - `namespace:` - ontology namespace
  - `def:` - definition with references in square brackets
- Use standard relationship types: `is_a`, `part_of`, `has_part`, etc.
- Follow existing term patterns for consistency

### Handling New Term Requests (NTRs)

- Check project conventions for temporary ID ranges
- Example: Some projects use ranges like `ONTO:777xxxx` for new terms
- Always check for ID clashes: `grep 'id: ONTO:777' src/ontology/{ontology}-edit.obo`
- NEVER guess ontology IDs - use search tools to find actual terms
- NEVER guess PMIDs for references - do web searches if needed

### Citations and References

- Cite publications appropriately: `def: "..." [PMID:nnnn, doi:mmmm]`
- Fetch full text when needed: `aurelian fulltext <PMID:nnn>` (also works with DOIs and URLs)
- All synonyms should include proper citations
- Never use empty brackets `[]` without a source

### Synonyms

Synonyms should include proper attribution:

**Correct:**
```
synonym: "alternative name" EXACT [PMID:12345678]
synonym: "abbrev" EXACT ABBREVIATION [PMID:12345678]
```

### Relationships and Logical Definitions

- All terms should have at least one `is_a` parent
- Logical definitions follow genus-differentia form
- Text definitions should mirror logical definitions
- Include source attribution for relationships when based on literature:

### Logical Definitions (intersection_of)

Example of proper intersection_of usage:

```
[Term]
id: ONTO:0000715
name: specific disease
def: "A general disease that involves specific location." [PMID:12345678]
is_a: ONTO:0001082 ! general disease
intersection_of: ONTO:0004971 ! general disease
intersection_of: disease_has_location UBERON:0000029 ! specific location
```

Note that in OWL this corresponds to: `'specific disease' EquivalentTo 'general disease' and 'disease has location' some 'specific location'`

## Obsoleting Terms

- Obsolete terms should have NO logical axioms (`is_a`, `relationship`, `intersection_of`)
- Obsolete terms may have one `replaced_by` tag (exact replacement)
- Or multiple `consider` tags (suggested alternatives)
- Always include obsolescence reason and tracker reference

Example of simple obsolescence:

```
[Term]
id: ONTO:0100334
name: obsolete term name
property_value: IAO:0000231 OMO:0001000
property_value: IAO:0000233 "https://github.com/{project}/issues/XXXX" xsd:anyURI
is_obsolete: true
replaced_by: ONTO:0100321
```

Example with considerations instead of replacement:

```
[Term]
id: ONTO:0100229
name: obsolete term name
def: "OBSOLETE. Original definition here." [original references]
property_value: IAO:0000231 OMO:0001000
property_value: IAO:0000233 "https://github.com/{project}/issues/XXXX" xsd:anyURI
is_obsolete: true
consider: ONTO:0100259
consider: ONTO:0100260
```

### Important Notes on Obsolescence

- Synonyms and xrefs can be migrated to replacement terms judiciously
- Never do complete merges with `alt_id` - use obsolescence with replacement instead
- No relationships should point to an obsolete term
- When obsoleting, you may need to rewire other terms to "skip" the obsoleted term

## Metadata Best Practices

- Link to issue trackers: `property_value: IAO:0000233 "https://github.com/{project}/issues/XXXX" xsd:anyURI`
- Sign new terms (don't tag pre-existing terms):
  ```
  property_value: http://purl.org/dc/terms/creator https://orcid.org/0000-0001-2345-6789
  ```
- All terms should have definitions with at least one reference (preferably PMID)
- Dates are typically auto-generated by build processes

## Syntax Checking

Validate OBO syntax using ROBOT:

```bash
robot convert --catalog src/ontology/catalog-v001.xml \
  -i src/ontology/{ontology}-edit.obo \
  -f obo \
  -o {ontology}-edit.TMP.obo
```

Use `-vvv` flag for full stack trace if there are errors.

## Design Patterns

Many OBO ontologies use DOSDP (Dead Simple Ontology Design Patterns):
- Check `src/patterns/dosdp-patterns/*.yaml` for project-specific patterns
- Follow existing patterns when creating similar terms
- Common patterns include:
  - Location-based disease patterns
  - Gene-related disease patterns
  - Part-of hierarchies
  - Abnormality patterns


## Important Reminders

- NEVER guess identifiers of any kind
- If you include an identifier not provided by the user, you MUST verify it
- PMIDs can be checked with `aurelian` or web search
- Always follow project-specific conventions and check existing examples
- When in doubt, ask for clarification rather than making assumptions
