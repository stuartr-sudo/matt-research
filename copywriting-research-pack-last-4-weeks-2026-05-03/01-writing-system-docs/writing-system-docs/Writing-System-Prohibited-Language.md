# Writing System Prohibited Language

This document captures the existing prohibited words and phrases from the failed-original Fichtean Writer setup.

Source:

[api/lib/fichteanWriter/core/craftRules.js](/Users/stuarta/stitch/api/lib/fichteanWriter/core/craftRules.js)

Purpose:

```text
Make prohibited language a deterministic input to the writer and validators, not a vague style preference.
```

## 1. Sentence-Level Rules

These rules come from `SENTENCE_RULES`.

- Every sentence should be under 15 words when this rule is enabled.
- No semicolons.
- No `which` followed by a clause.
- If a sentence has comma + `and` + more information, prefer splitting it.
- Each sentence should work as its own micro-revelation.

These should be implemented as deterministic checks where possible.

## 2. Universal Banned Phrases

The writer should never use these phrases:

- "But here's where it gets interesting"
- "And that's not even the weird part"
- "And that's not even the strangest part"
- "Now pay attention to this part"
- "What nobody expected was"
- "It remains one of"
- "One-of-a-kind specimen"
- "The truth is"
- "Here's the reality"
- "Here's the thing"
- "What if I told you"
- "The secret to"
- "In today's world"
- "At the end of the day"
- "Let's be real"
- "Let's be honest"
- "Believe it or not"
- "Plot twist"
- "Spoiler alert"
- "The reality is"
- "What most people don't realize"
- "Nobody talks about this"
- "This is going to blow your mind"
- "I'll never look at"
- "Wait for it"

## 3. Banned Openers

The writer should never start a hook, kicker, or section with these openers:

- "Turns out"
- "Let me tell you about"
- "In this video"
- "Today we're going to"
- "So basically"
- "Interestingly enough"
- "The truth is"
- "Here's the thing"
- "What if I told you"
- "Ever wondered"
- "Have you ever"
- "Did you know"
- "Picture this"
- "Imagine"
- "Let me paint a picture"
- "Story time"
- "Quick story"
- "Real talk"
- "PSA"
- "Hot take"
- "Unpopular opinion"
- "Hear me out"

## 4. AI Cliches

The writer should avoid these AI-coded words and phrases:

- "landscape"
- "leverage"
- "delve into"
- "tapestry"
- "it's important to note"
- "in the realm of"
- "navigate the complexities"
- "unlock the potential"
- "elevate your"
- "supercharge"
- "game-changer"
- "game changing"
- "revolutionary"
- "cutting-edge"
- "state-of-the-art"
- "paradigm shift"
- "seamless"
- "robust"
- "holistic"
- "synergy"
- "streamline"
- "optimize for"
- "drill down"
- "deep dive into"
- "at scale"
- "world-class"
- "next-level"
- "thought leader"

## 5. CTA Patterns

These are banned in the body and in any pre-payoff section.

They may only appear if the current section is `exit_cta` and the section contract explicitly permits a CTA.

- "link in bio"
- "sign up"
- "get started"
- "learn more at"
- "visit our"
- "check out our"
- "subscribe to"
- "follow us"
- "join our"
- "download our"
- "use code"
- "promo code"
- "discount"
- "free trial"
- "click the link"
- "tap the link"
- "head to our"
- "available at"
- "shop now"
- "buy now"
- "order now"
- "get yours"
- "limited time"
- "act now"
- "don't miss"
- "comment"
- "save this"
- "like and subscribe"
- "pause here"
- "replay"
- "if this helped you"

## 6. Selling Patterns

These are prohibited unless the section contract explicitly says the article should mention the brand, product, or offer.

- "our product"
- "our service"
- "our platform"
- "our solution"
- "our tool"
- "our app"
- "our team"
- "our company"
- "we offer"
- "we provide"
- "we built"
- "we created"
- "we designed"
- "we help"
- "we make"
- "you should buy"
- "you should try"
- "you should use"

## 7. Hedging Words

These are banned in headlines and in the first and last sentence of body sections:

- "might"
- "could"
- "perhaps"
- "possibly"
- "somewhat"
- "relatively"
- "arguably"

Implementation note:

```text
The existing Fichtean rule treats these as runtime warnings, but this writing-system prototype should treat them as deterministic validation failures in restricted locations unless the section contract explicitly allows legal uncertainty wording.
```

For legal, regulatory, financial, or medical topics, this must be handled carefully. The system should not remove legally necessary uncertainty. Instead, the section plan should specify approved uncertainty wording when uncertainty is required.

## 8. Connector Rule

Connector phrases should feel specific to the current article, not generic.

Hard rules from the existing setup:

- Use at least three connectors per piece where the format is long enough.
- Do not repeat connector phrases in one article.
- Do not use banned connector phrases.
- If a connector could work in any article about any topic, it is too generic.

For this system, connector validation should check for repeated section-ending patterns and generic signposts.

## 9. Deterministic Validation Targets

The runner should create deterministic checks for:

- exact banned phrase matches,
- case-insensitive banned opener matches at section starts,
- case-insensitive banned opener matches after Markdown headings,
- AI cliche matches,
- CTA matches outside `exit_cta`,
- selling pattern matches unless explicitly allowed,
- hedging words in restricted locations,
- sentence length over the configured limit,
- semicolons when sentence rules are enabled,
- `which` clause pattern when sentence rules are enabled.

## 10. Stage Usage

These rules should be supplied to:

- Route + Structure Outliner, so it can include `must_not_do` guidance,
- Section Writer, so it avoids the phrases before drafting,
- Section Validator, so it rejects sections that pass structure but fail language gates,
- Whole-Piece Validator, so it catches repeated or escaped patterns.

The rules should also be included in the stable cached Anthropic system block for Section Writer calls.
