This follows a simple phrase based search process.

## Search Features
- Use "+" or "-" to denote mandatory or prohibited matches of a given phrase.
- The very first word should have "+" or "-" next to it.
- The very first word must not be quoted.
- Use quotes to group phrases.
- Searches are case-insensitive such that upper and lower case letters are treated as indistinguishable.

## Examples

Consider the following titles:
- "My Apple"
- "My Red Apple"
- "Red Apple"
- "Blue Apple"
- "My Orange"
- "Yellow Banana"
- "My red hat is covering up an apple."

Using a search of `+my apple` should produce the following results:
- "My Apple"
- "My Red Apple"

Using a search of `+my +apple` should produce the following results:
- "My Apple"
- "My Red Apple"

Using a search of `+my -red +apple` should produce the following results:
- "My Apple"

Using a search of `+my +red -apple` should produce the following results:
- no results

Using a search of `+my -red -apple` should produce the following results:
- "My Orange"
