This follows a simple phrase based search process with wildcard support.

## Search Features
- Use `+` or `-` to denote mandatory or prohibited matches of a given phrase.
- The very first word may need to have `+` or `-` next to it.
- To match a single word or phrase, a wildcard `*` and a `+` must be used, such as `* +word1` or `* +"my phrase"`.
- To match multiple words or multiple phrases, the leading wildcard `*` is not necessary.
- The `+` and `-` may be ignored if there is only a single word.
- Use quotes to group phrases.
- Searches are case-insensitive such that upper and lower case letters are treated as indistinguishable.
- Each space separated word or phrase is combined using an `or` condition except when the following word or phrase does not have a leading `+` or `-`.
- The `+` and `-` may be ignored if there is only a single word.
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
- "My Apple"
- "My Red Apple"
- "Red Apple"
- "Blue Apple"
- "My Orange"
- "My red hat is covering up an apple."

Using a search of `"my apple"` should produce the following results:
- no results

Using a search of `+my apple` should produce the following results:
- "My Apple"
- "My Red Apple"
- "Red Apple"
- "Blue Apple"
- "My Orange"
- "My red hat is covering up an apple."

Using a search of `+my +apple` should produce the following results:
- "My Apple"
- "My Red Apple"
- "Red Apple"
- "Blue Apple"
- "My Orange"
- "My red hat is covering up an apple."

Using a search of `+my -red +apple` should produce the following results:
- "My Apple"
- "Blue Apple"
- "My Orange"

Using a search of `+my +red -apple` should produce the following results:
- no results

Using a search of `+my -red -apple` should produce the following results:
- "My Orange"

Using a search of `-red +"red apple"` should produce the following results:
- "My Red Apple"
- "Red Apple"