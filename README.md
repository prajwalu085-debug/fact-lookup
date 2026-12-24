# fact-lookup
Fact Lookup Implementation

- The system uses approved documents as sources.
- Unapproved documents are excluded using "d.approved === true".
- Search matches meaningful query terms with approved documents.
- Facts are returned only when supported by approved documents.
- Each result displays its source title and section.

Testing

- Tested facts from approved documents.
- Tested exclusion of unapproved documents.
- Tested queries with no supporting facts.

Result: Only supported facts from approved sources are returned.
