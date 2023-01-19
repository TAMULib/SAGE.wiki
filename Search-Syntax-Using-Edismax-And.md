This follows a simple phrase based search process with wildcard support.

## Search Features
- The wildcard character `*` is supported, such as `wor*`.
- Every search should start with a single wildcard `*`.
- This generally peforms exact matches unless wildcards are used.
- After the first wildcard, then `+` or `-` may be used to denote mandatory or prohibited matches of a given phrase.
- Use quotes to group phrases.
- Quoted phrase may ignore words such as "and" and "or" when matching.
- Searches are case-insensitive such that upper and lower case letters are treated as indistinguishable.
- Each space separated word or phrase is combined using an `and` condition except when the following word or phrase does not have a leading `+` or `-`.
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

Using a search of `* my apple` should produce the following results:
- "My Apple"
- "My Red Apple"
- "My red hat is covering up an apple."

Using a search of `* "my apple"` should produce the following results:
- "My Apple"
- "My Red Apple"

Using a search of `* +my apple` should produce the following results:
- "My Apple"
- "My Red Apple"
- "My red hat is covering up an apple."

Using a search of `* +my +apple` should produce the following results:
- "My Apple"
- "My Red Apple"
- "My red hat is covering up an apple."

Using a search of `* +my -red +apple` should produce the following results:
- "My Apple"

Using a search of `* +my +red -apple` should produce the following results:
- no results

Using a search of `* +my -red -apple` should produce the following results:
- "My Orange"

Using a search of `* -red +"red apple"` should produce the following results:
- "My Red Apple"
- "Red Apple"