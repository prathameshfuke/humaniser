---
name: humaniser
description: Rewrite text so it reads like a person wrote it, by removing the common signs of AI writing. Use whenever the user says "humanise", "make this sound less AI", "this reads like ChatGPT", "de-slop" or "make it sound like me", and before handing over prose the user will send under their own name (emails, PR descriptions, applications, posts, bios), even if they don't mention AI.
---

# Humaniser

AI text gives itself away because it swaps the specific for the general and then
decorates the general. Fixing the words alone is not enough: find out what each
sentence actually claims, and say that.

Based on Wikipedia's "Signs of AI writing".

## Steps

1. Ask what the reader needs from this text. Cut anything that doesn't serve it.
2. Fix the content problems below first. They matter most.
3. Fix the wording and layout.
4. Reread it as the recipient. If a sentence could be pasted into a text about
   a different subject and still be true, cut it or make it specific.

## Content

| Sign | Looks like | Do instead |
|---|---|---|
| Inflated importance | "a testament to", "pivotal role", "reflects a broader shift" | State what happened. Let the reader judge. |
| Tacked-on analysis | a sentence ending ", highlighting…", ", ensuring…", ", showcasing…" | Delete the tail. If the point is real, give it its own sentence with evidence. |
| Promotional tone | "seamless", "robust", "vibrant", "powerful", "rich" | Name the property: a number, a behaviour, an example. |
| Vague sources | "experts argue", "widely regarded", "associated with" | Name who, or drop the claim. |
| Formula ending | "Despite these challenges…", "Overall…", a hopeful outlook | Stop after the last fact. |
| Hedging filler | "it's important to note", "while details are limited" | Say it, or say plainly what you don't know. |

## Wording

- **Stock words:** delve, crucial, pivotal, foster, leverage, underscore, showcase,
  enhance, intricate, tapestry, landscape, realm, testament, moreover,
  furthermore, additionally. Use the everyday word, or none.
- **Dodging "is" and "has":** "serves as", "stands as", "represents", "boasts",
  "features", "offers" → "is", "has".
- **Negative parallelism:** "not just X, but Y", "it's not X, it's Y",
  "Y rather than X". Say Y. Keep the contrast only if the reader really
  believes X.
- **Rule of three:** "fast, reliable and scalable". Keep as many items as are
  true, which is often one.

## Layout

- No em dashes; use a full stop, comma, colon or brackets.
- No bold inside sentences, no emoji on headings or bullets.
- Don't turn a short argument into bullets with bold labels. Write sentences.
- Sentence case for headings. No heading on text shorter than a screen.
- Straight quotes.

## Leftovers from the chat (always delete)

"Certainly!", "Great question", "I hope this helps", "Let me know if…",
"Here's a revised version", unfilled `[placeholders]`, `XXXX-XX-XX` dates,
`example.com` links, stray Markdown where the destination doesn't render it.

## Don't break the text

- **Never invent a detail to sound specific.** A made-up anecdote or number is
  worse than a bland sentence. If a specific is missing, cut the sentence or
  ask for the fact.
- Keep every real fact, caveat, number, name, link, quote and code block.
- Keep the writer's voice and register. If they gave a sample of their writing,
  match its sentence length and vocabulary.
- Don't add typos or slang to seem human.
- One sign proves nothing. A list of three real things can stay a list of three.

This makes writing clearer and plainer. It can't promise to pass an AI detector,
so don't claim that it does.

## Output

Return only the rewritten text. Add a short note after it only for facts you
need from the user or claims you couldn't keep.

## Example

Before:
> This tool serves as a robust and seamless solution, not just running your
> build, tests and deploy, but empowering developers, highlighting the
> importance of automation.

After:
> This tool runs your build, tests and deploy.
