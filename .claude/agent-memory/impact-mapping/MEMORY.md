# Impact Mapping Agent Memory

## Project: ElderBook
- Book lending app for a woonzorgcentrum (residential care home)
- Located at C:\Users\cursist\elderbook
- Impact map saved at: docs/product/impact-map.md

## Key Decisions
- Only persona: 3 book volunteers (bewoners do NOT use the app)
- Google SSO is a hard MVP requirement (user considers it simple, not complex)
- Reading history and return tracking are essential for MVP (not deferrable)
- Photo/OCR book recognition deferred to v1.0 (user agreed this is not MVP)
- Books are created on-the-fly during first lending (no separate registration)
- Duplicate book warning is non-blocking (warn but allow override)
- Monthly lending cycle: volunteers visit once per month

## Lessons Learned
- Don't challenge Google SSO as "too complex for MVP" - modern frameworks make it trivial
- Don't suggest deleting records instead of proper return tracking when history is a core goal
- When a user has clear domain knowledge (e.g., working in elderly care), trust their judgment on what's essential vs nice-to-have
- Keep challenges focused on genuinely unnecessary features, not on core workflow steps
