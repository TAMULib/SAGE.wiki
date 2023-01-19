This follows a simple phrase based search process.

## Search Features
- Use `+` or `-` to denote mandatory or prohibited matches of a given phrase.
- The very first word should have `+` or `-` next to it.
- The `+` and `-` may be ignored if there is only a single word.
- The very first word must not be quoted.
- Use quotes to group phrases.
- Searches are case-insensitive such that upper and lower case letters are treated as indistinguishable.
- To match only a quoted string, use this trick: `-word1 +"word1 word2"`.
- Each space separated term is combined using an `and` condition.
- Explicitly add either the word `AND` or the word `OR` between each space separated word to override the default combining condition.

## Examples

Consider the following titles:
- "My Apple"
- "My Red Apple"
- "Red Apple"
- "Blue Apple"
- "My Orange"
- "Yellow Banana"
- "My red hat is covering up an apple."

Using a search of `my apple` should produce the following results:
- no results

Using a search of `"my apple"` should produce the following results:
- no results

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

Using a search of `-red +"red apple"` should produce the following results:
- "My Red Apple"
- "Red Apple"

Using a search of `my OR apple` should produce the following results:
- no results

Using a search of `+my OR +apple` should produce the following results:
- "My Apple"
- "My Red Apple"
- "Red Apple"
- "Blue Apple"
- "My red hat is covering up an apple."