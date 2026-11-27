---
name: unsloppable
description: "Cut AI tells from any writing: comments, docs, PR bodies, commit messages, chat replies."
disable-model-invocation: true
---

# Unsloppable

Rewrite text until no rule below fires. Keep the meaning and the intended tone.

The arguments name a file, a path glob, or pasted text. With none, rewrite your previous reply. Edit files in place; return pasted text rewritten.

Rule numbers are stable ids that other skills cite. A removed rule leaves its number unused.

Done when every rule has been checked against every sentence.

## Rules

### Words

1. Use the plain word: "use", not "utilize" or "leverage".
2. Say "is" or "has", not "serves as", "stands as", "boasts", "features".
3. Drop AI vocabulary: additionally, crucial, delve, enhance, foster, landscape, pivotal, robust, seamless, showcase, testament, underscore, vibrant.
4. Drop abstract metaphor nouns: substrate, wedge, vector, nexus, primitive, harness, surface, scaffolding, paradigm, ratchet, north star, flywheel. Name the concrete thing.
5. Use a literal phrase instead of a metaphor, aphorism, personified code, or figurative verb.
6. Cut adverbs. Use a stronger verb, or give the number.
7. One name per thing. Repeat it.

### Sentences

8. One idea per sentence. Split a sentence the reader has to reread.
9. Whole sentences with their articles and verbs. Spell out arrows and abbreviations.
10. Active voice. Name the actor unless it is unknown or irrelevant.
11. Cut filler. "In order to" becomes "to". Delete "it is important to note that".
12. Cut trailing "-ing" phrases that add no fact ("ensuring…", "highlighting…").
13. At most one hedge, and only "may".
14. Name the source of a claim ("experts believe" names no one), or delete the claim.

### Claims

15. Say what it does, by mechanism or number, not how it feels. Cut a sentence that could appear unchanged in another project's docs.
16. State the point instead of "not just X, but Y".
17. Use as many items as there are. Three is not a default.
18. Write "from X to Y" only when X and Y sit on a real scale.
19. End on a specific plan or fact. Cut the generic conclusion.

### Voice

20. Open with the answer. Cut praise and agreement openers.
21. Cut chatbot phrases ("I hope this helps!", "Let me know if…").

### Punctuation and format

22. Use a period or a comma where a dash or parenthetical would sit. Hyphens join compound words only.
23. A colon goes before a list or an example.
24. Bold only a lead-in that ends in a period and adds new detail. A bold label that restates its line goes.
25. Bold no proper nouns or acronyms for emphasis.
26. Sentence case headings.
27. Straight quotes.
28. No decorative emojis.
