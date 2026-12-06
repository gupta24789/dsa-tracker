# Strings — Detailed Intuition Methodology

> **How to use these notes**
>
> A string is a sequence of characters, so many string problems are array problems with character-specific constraints. The important skill is recognising whether the problem is about positions, a contiguous window, character frequencies, pattern matching, palindromes, DP over two strings, or prefixes.
>
> These notes preserve the seven patterns from the source: Two Pointers, Sliding Window, Hashing for Anagrams/Frequency, String Matching, Palindrome Techniques, String DP, and Prefix/Suffix Tricks.

---

# 1. Understand Strings as Sequences

## 1.1 The intuition

A string is like a necklace of characters:

```text
"c  a  t"
 0  1  2
```

You can access a character by index in O(1), but most string objects are immutable. In Python, changing a character in place is not allowed; creating a modified string generally builds a new object.

This leads to an important implementation habit:

- Use indices and pointers while scanning.
- Use a list of characters when repeated in-place edits are needed.
- Use `"".join(parts)` when building a string from many pieces, rather than repeatedly concatenating in a loop.

## 1.2 Useful complexity facts

Let `n` be the string length and `k` the length of a requested substring.

| Operation | Typical Python cost | Reason |
|---|---:|---|
| `s[i]` | O(1) | Indexed character access |
| `s[a:b]` | O(k) | Creates a new substring |
| `s1 + s2` | O(len(s1) + len(s2)) | Builds a new string |
| `s.lower()` | O(n) | Produces transformed characters |
| `sorted(s)` | O(n log n) comparisons | Sorts characters |
| `"".join(parts)` | O(total output length) | Builds final string |

A string is not a linked list: random access is O(1), but middle insertion/deletion requires constructing a new string or using a mutable list.

## 1.3 Pattern recognition

| Signal in the problem | First pattern to consider |
|---|---|
| Palindrome / compare ends / reverse | Two pointers |
| Longest or shortest substring satisfying a condition | Sliding window |
| Anagram / same character counts / mapping | Hashing |
| Find a pattern inside a text | KMP / Rabin-Karp / Z |
| Longest or count palindromic substring | Expand around centre |
| Two strings + edit / common subsequence | String DP |
| Common prefix | Prefix/suffix technique |

The word *substring* usually means contiguous. The word *subsequence* means order-preserving but not necessarily contiguous. This distinction changes the algorithm.

---

# 2. Pattern 1 — Two Pointers on Strings

## 2.1 Problem understanding

Two pointers start at opposite ends of the string and move inward.

This is natural when the condition compares symmetric positions:

```text
r a c e c a r
L           R
```

If the characters match, those two positions satisfy the palindrome condition. Move both pointers inward.

## 2.2 Palindrome check

A string is a palindrome if it reads the same forward and backward.

At each step:

- If `s[left] != s[right]`, the string is not a palindrome.
- Otherwise increment `left` and decrement `right`.
- Stop when the pointers meet or cross.

```python
def isPalindrome(s):
    left = 0
    right = len(s) - 1

    while left < right:
        if s[left] != s[right]:
            return False

        left += 1
        right -= 1

    return True
```

For `"racecar"`:

| Comparison | Result |
|---|---|
| `r == r` | Move inward |
| `a == a` | Move inward |
| `c == c` | Move inward |
| Middle `e` | Done |

The total time is O(n), and auxiliary space is O(1).

## 2.3 Valid Palindrome: ignore non-alphanumeric characters

A common variant ignores spaces, punctuation, and case.

Example:

```text
"A man, a plan, a canal: Panama"
```

We should compare only alphanumeric characters and treat uppercase/lowercase as equal.

```python
def isValidPalindrome(s):
    left = 0
    right = len(s) - 1

    while left < right:
        while left < right and not s[left].isalnum():
            left += 1

        while left < right and not s[right].isalnum():
            right -= 1

        if s[left].lower() != s[right].lower():
            return False

        left += 1
        right -= 1

    return True
```

Why skip inside the pointer loops? A punctuation character should not participate in the comparison, so move past it without consuming a pair.

This implementation uses Python's Unicode-aware `isalnum()` and `lower()`. Some interview problems explicitly restrict input to ASCII; follow the problem's character rules.

## 2.4 Reverse a string

For a mutable list of characters, swap the two ends and move inward:

```python
def reverseCharacters(chars):
    left = 0
    right = len(chars) - 1

    while left < right:
        chars[left], chars[right] = chars[right], chars[left]
        left += 1
        right -= 1
```

This modifies the list in place:

- Time: O(n).
- Auxiliary space: O(1).

For an immutable Python string, return `s[::-1]` or `"".join(reversed(s))`; those create a new string.

## 2.5 Invariant

At every step, the already-processed outer pairs satisfy the required symmetric condition. Only the unprocessed middle section remains.

**Remember:** opposite-end pointers are useful when the answer depends on matching or comparing symmetric positions.

---

# 3. Pattern 2 — Sliding Window on Strings

## 3.1 Problem understanding

A substring is contiguous. A sliding window represents a contiguous range:

```text
s = a b c a b c
    L     R
```

Instead of generating every substring, maintain information about the current range and move the endpoints.

Two common forms:

- **Fixed-size window:** the window length is known, such as an anagram search where the window must equal the pattern length.
- **Dynamic window:** the window expands and shrinks based on a condition, such as longest substring with no repeated characters.

## 3.2 Dynamic window: longest substring without repeating characters

Define the current window `[left, right]` to contain no repeated characters.

As `right` advances:

- Add the new character.
- If it appeared inside the current window, move `left` past its previous occurrence.
- Update the maximum valid window length.

A last-seen-index map allows `left` to jump directly rather than moving one position at a time.

```python
def lengthOfLongestSubstring(s):
    last_seen = {}
    left = 0
    best = 0

    for right, char in enumerate(s):
        if char in last_seen and last_seen[char] >= left:
            left = last_seen[char] + 1

        last_seen[char] = right
        best = max(best, right - left + 1)

    return best
```

### Dry run: `"abcabc"`

| Right character | Action | Current window | Best |
|---|---|---|---:|
| `a` at 0 | Add | `a` | 1 |
| `b` at 1 | Add | `ab` | 2 |
| `c` at 2 | Add | `abc` | 3 |
| `a` at 3 | Move left past old `a` | `bca` | 3 |
| `b` at 4 | Move left past old `b` | `cab` | 3 |
| `c` at 5 | Move left past old `c` | `abc` | 3 |

The key condition `last_seen[char] >= left` prevents a stale occurrence that is already outside the window from moving `left` backward.

Time: O(n) average, space: O(min(n, alphabet size)).

## 3.3 Minimum Window Substring

Given strings `s` and `t`, find the smallest window in `s` containing every character of `t` with the required multiplicity.

Example:

```text
s = "ADOBECODEBANC"
t = "ABC"
answer = "BANC"
```

Maintain:

- `need`: required count of each character.
- `window`: counts in the current window.
- `formed`: number of distinct required characters whose required count has been met.
- `required`: number of distinct characters in `need`.

Expand right until all required counts are satisfied. Then shrink left while the window remains valid, recording the smallest valid window.

```python
from collections import Counter, defaultdict

def minWindow(s, t):
    if not s or not t:
        return ""

    need = Counter(t)
    window = defaultdict(int)

    required = len(need)
    formed = 0

    left = 0
    best_length = float("inf")
    best_start = 0

    for right, char in enumerate(s):
        window[char] += 1

        if char in need and window[char] == need[char]:
            formed += 1

        while formed == required:
            current_length = right - left + 1

            if current_length < best_length:
                best_length = current_length
                best_start = left

            left_char = s[left]
            window[left_char] -= 1

            if (
                left_char in need
                and window[left_char] < need[left_char]
            ):
                formed -= 1

            left += 1

    if best_length == float("inf"):
        return ""

    return s[best_start:best_start + best_length]
```

Why not stop as soon as a valid window is found? A valid larger window may contain unnecessary characters. Shrinking left checks whether we can keep the required character counts while making the answer smaller.

Time: O(n + m) expected, where `n = len(s)` and `m = len(t)`; space depends on the character sets.

## 3.4 Fixed window: Find All Anagrams in a String

An anagram has exactly the same character frequencies.

For pattern `p`, every candidate window must have length `len(p)`. So slide a fixed-size window and compare its frequency counts.

For lowercase English letters, a 26-element array is enough:

```python
def findAnagrams(s, p):
    if len(p) > len(s):
        return []

    need = [0] * 26
    window = [0] * 26

    for char in p:
        need[ord(char) - ord("a")] += 1

    result = []
    k = len(p)

    for i, char in enumerate(s):
        window[ord(char) - ord("a")] += 1

        if i >= k:
            old_char = s[i - k]
            window[ord(old_char) - ord("a")] -= 1

        if i >= k - 1 and window == need:
            result.append(i - k + 1)

    return result
```

This assumes lowercase English letters. For a larger alphabet, use `Counter` or a frequency map.

The `window == need` comparison costs O(26), a constant for a fixed lowercase alphabet. Time is O(n), extra space O(1) under that assumption.

## 3.5 Longest substring with at most K distinct characters

The dynamic-window idea generalises.

Maintain a count map. Expand right. While the number of distinct characters exceeds `k`, shrink from the left.

```python
from collections import defaultdict

def lengthOfLongestSubstringKDistinct(s, k):
    if k <= 0:
        return 0

    counts = defaultdict(int)
    left = 0
    best = 0

    for right, char in enumerate(s):
        counts[char] += 1

        while len(counts) > k:
            old = s[left]
            counts[old] -= 1

            if counts[old] == 0:
                del counts[old]

            left += 1

        best = max(best, right - left + 1)

    return best
```

## 3.6 Why sliding window works

The usual linear-time sliding-window method relies on a monotonicity property: once a window violates the constraint, moving the left boundary forward can restore validity, and moving it forward does not require revisiting earlier right positions.

This is natural for constraints such as “no duplicates” or “at most K distinct”. Not every substring problem has this property; some require prefix sums, DP, or another technique.

## 3.7 Invariant and complexity

For a valid-window problem, maintain the chosen condition over the current window. Each pointer moves only forward, so each character enters and leaves at most once.

- Typical time: O(n).
- Space: O(alphabet size) or O(n) depending on stored character state.

**Remember:** expand right to discover candidates; shrink left until the current window satisfies the required condition again.

---

# 4. Pattern 3 — Hashing for Anagrams / Frequency

## 4.1 Anagrams are frequency equality

Two strings are anagrams if they contain the same characters with the same counts, regardless of order.

Example:

```text
"listen" and "silent"
```

Both have the same character-frequency map.

A sorted-string comparison also works, but sorting costs O(n log n). A frequency map or fixed alphabet count takes O(n).

## 4.2 Valid Anagram

```python
from collections import Counter

def isAnagram(s, t):
    return Counter(s) == Counter(t)
```

For lowercase English letters, use an array of size 26:

```python
def isAnagramLowercase(s, t):
    if len(s) != len(t):
        return False

    counts = [0] * 26

    for a, b in zip(s, t):
        counts[ord(a) - ord("a")] += 1
        counts[ord(b) - ord("a")] -= 1

    return all(value == 0 for value in counts)
```

The paired increment/decrement works because every character in one string must be balanced by the same character in the other.

## 4.3 Group Anagrams

All strings with the same frequency signature belong in the same group.

A tuple of 26 counts can serve as a hashable key:

```python
from collections import defaultdict

def groupAnagrams(strs):
    groups = defaultdict(list)

    for word in strs:
        counts = [0] * 26

        for char in word:
            counts[ord(char) - ord("a")] += 1

        groups[tuple(counts)].append(word)

    return list(groups.values())
```

This assumes lowercase English letters. For arbitrary Unicode, use a tuple of sorted `(character, count)` pairs or another canonical key.

For `n` words with total character count `S`, building frequency signatures takes O(S) for a fixed alphabet. Space is proportional to the signatures and stored words.

## 4.4 Isomorphic Strings

Two strings are isomorphic when there is a one-to-one mapping from characters in the first string to characters in the second, preserving positions.

Example:

```text
egg → add
```

Mapping:

```text
e → a
g → d
```

A character cannot map to two different characters, and two characters cannot map to the same target character.

```python
def isIsomorphic(s, t):
    if len(s) != len(t):
        return False

    forward = {}
    backward = {}

    for a, b in zip(s, t):
        if a in forward and forward[a] != b:
            return False

        if b in backward and backward[b] != a:
            return False

        forward[a] = b
        backward[b] = a

    return True
```

Why two maps? The forward map enforces consistency; the reverse map enforces one-to-one uniqueness.

## 4.5 Sort Characters by Frequency

Count characters and order them by descending frequency:

```python
from collections import Counter

def frequencySort(s):
    counts = Counter(s)

    ordered = sorted(
        counts.items(),
        key=lambda item: item[1],
        reverse=True
    )

    return "".join(char * count for char, count in ordered)
```

When two characters have the same frequency, their relative order is not specified by this implementation. If the problem requires a tie rule, add it to the sort key.

## 4.6 Invariant and complexity

A frequency signature uniquely represents the multiset of characters.

- Anagram test with a fixed alphabet: O(n) time, O(1) auxiliary space.
- Group Anagrams with a fixed alphabet: O(total characters + number of words × alphabet size).
- Isomorphic check: O(n) expected time, O(alphabet size) map space.

**Remember:** anagrams share a frequency signature; isomorphic strings share a consistent bijection between character identities.

---

# 5. Pattern 4 — String Matching (KMP / Rabin-Karp / Z-Function)

## 5.1 Problem understanding

Given a text and a pattern, find where the pattern occurs in the text.

Naive matching tries the pattern at every possible starting position. When a mismatch occurs late, many earlier character comparisons are repeated.

For text length `n` and pattern length `m`, the naive worst-case time is O(nm).

KMP, Rabin-Karp, and the Z-function family avoid much of this repeated work.

## 5.2 KMP: the key idea

KMP preprocesses the pattern using an array commonly called `LPS`:

**LPS[i]** = length of the longest proper prefix of `pattern[:i+1]` that is also a suffix of that same substring.

“Proper” means the prefix cannot be the entire substring.

For:

```text
pattern = "ABCABC"
LPS     = [0, 0, 0, 1, 2, 3]
```

At the final character, `"ABC"` is both a prefix and suffix.

Why is this useful? Suppose a mismatch happens after matching `"ABC"`. We do not need to restart from the beginning; the matched suffix `"ABC"` is also a pattern prefix, so KMP can resume from the corresponding prefix length.

## 5.3 Build the LPS array

```python
def buildLPS(pattern):
    lps = [0] * len(pattern)

    length = 0
    i = 1

    while i < len(pattern):
        if pattern[i] == pattern[length]:
            length += 1
            lps[i] = length
            i += 1

        elif length > 0:
            # Try the next shorter border.
            length = lps[length - 1]

        else:
            lps[i] = 0
            i += 1

    return lps
```

The two indices play different roles:

- `i` moves through the pattern.
- `length` tracks the current candidate prefix/suffix length.

On mismatch, `i` does not move immediately. We shorten the candidate border using the LPS information.

## 5.4 KMP search

```python
def kmpSearch(text, pattern):
    if pattern == "":
        return list(range(len(text) + 1))

    lps = buildLPS(pattern)
    matches = []

    i = 0  # text index
    j = 0  # pattern index

    while i < len(text):
        if text[i] == pattern[j]:
            i += 1
            j += 1

            if j == len(pattern):
                matches.append(i - j)
                j = lps[j - 1]

        elif j > 0:
            j = lps[j - 1]

        else:
            i += 1

    return matches
```

This returns all starting indices, including overlapping matches.

## 5.5 KMP dry run: prefix/suffix reuse

For:

```text
pattern = "ABCABC"
LPS = [0, 0, 0, 1, 2, 3]
```

If `"ABC"` has already matched and the next text character mismatches the next pattern character, KMP uses:

```text
j = lps[j - 1]
```

If `j` was 3, it becomes `lps[2] = 0` for this exact pattern. For a pattern with a non-empty border at that point, it would resume at that shorter prefix instead of restarting all the way from zero.

The important rule is to reuse the longest suffix already known to be a pattern prefix.

## 5.6 Rabin-Karp: rolling hash

Rabin-Karp compares hashes of fixed-length windows with the pattern hash.

- Compute the pattern hash.
- Compute the first text-window hash.
- Slide the window by removing the outgoing character and adding the incoming character.
- When hashes match, verify the actual substring to protect against collisions.

A hash match is only a candidate match, not proof of equality.

```python
def rabinKarp(text, pattern, base=256, mod=1_000_000_007):
    n, m = len(text), len(pattern)

    if m == 0:
        return list(range(n + 1))
    if m > n:
        return []

    highest_power = pow(base, m - 1, mod)

    pattern_hash = 0
    window_hash = 0

    for i in range(m):
        pattern_hash = (pattern_hash * base + ord(pattern[i])) % mod
        window_hash = (window_hash * base + ord(text[i])) % mod

    result = []

    for start in range(n - m + 1):
        if window_hash == pattern_hash:
            if text[start:start + m] == pattern:
                result.append(start)

        if start < n - m:
            outgoing = ord(text[start]) * highest_power
            window_hash = (
                (window_hash - outgoing) * base
                + ord(text[start + m])
            ) % mod

    return result
```

With a suitable modulus and base, collisions are unlikely, but verification preserves correctness. Expected running time is often close to O(n + m); worst-case collisions can cause extra comparisons.

## 5.7 Z-function

The Z-array stores:

> `z[i]` = length of the longest substring starting at `i` that matches a prefix of the entire string.

For pattern matching, combine:

```text
pattern + separator + text
```

A position whose Z-value equals the pattern length is a match.

```python
def zFunction(s):
    n = len(s)
    z = [0] * n
    left = right = 0

    for i in range(1, n):
        if i <= right:
            z[i] = min(right - i + 1, z[i - left])

        while i + z[i] < n and s[z[i]] == s[i + z[i]]:
            z[i] += 1

        if i + z[i] - 1 > right:
            left = i
            right = i + z[i] - 1

    return z


def zSearch(text, pattern):
    if pattern == "":
        return list(range(len(text) + 1))

    separator = object()
    combined = list(pattern) + [separator] + list(text)
    z = zFunction(combined)

    offset = len(pattern) + 1
    return [
        i - offset
        for i in range(offset, len(combined))
        if z[i] >= len(pattern)
    ]
```

Using a unique separator object avoids accidental collision with a character in the input.

## 5.8 Which matching algorithm?

| Algorithm | Main idea | Typical time | Useful when |
|---|---|---:|---|
| KMP | Reuse matched prefix/suffix via LPS | O(n + m) | One pattern, deterministic linear time |
| Rabin-Karp | Rolling hash over windows | Expected O(n + m) | Multiple fixed-length comparisons / hash-friendly problems |
| Z-function | Prefix matches at every position | O(n + m) after concatenation | Prefix matches / pattern matching |

## 5.9 Complexity and invariant

KMP:

- LPS construction: O(m).
- Search: O(n).
- Extra space: O(m).

**Invariant to remember:** after a mismatch, do not discard information about the matched text. Reuse the longest suffix that is also a pattern prefix (KMP), or reuse the rolling window hash (Rabin-Karp).

---

# 6. Pattern 5 — Palindrome Techniques

## 6.1 Expand Around Center

A palindrome is symmetric around its centre.

The centre can be:

- A character (odd-length palindrome).
- A gap between two characters (even-length palindrome).

For a string of length `n`, there are:

\[
n + (n-1) = 2n-1
\]

possible centres.

For each centre:

1. Set `left` and `right`.
2. While both are in bounds and characters match, expand outward.
3. The last valid range is a palindrome.
4. Update the best answer or count.

## 6.2 Why checking centres is sufficient

Every palindrome has a unique centre:

- Odd length: its middle character.
- Even length: the gap between its two middle characters.

If we expand from every possible centre, every palindromic substring is considered.

## 6.3 Longest Palindromic Substring

```python
def longestPalindrome(s):
    if not s:
        return ""

    best_start = 0
    best_length = 1

    def expand(left, right):
        nonlocal best_start, best_length

        while (
            left >= 0
            and right < len(s)
            and s[left] == s[right]
        ):
            length = right - left + 1

            if length > best_length:
                best_start = left
                best_length = length

            left -= 1
            right += 1

    for center in range(len(s)):
        expand(center, center)       # odd length
        expand(center, center + 1)   # even length

    return s[best_start:best_start + best_length]
```

For `"babad"`, the answer can be `"bab"` or `"aba"`; both have length 3.

## 6.4 Count Palindromic Substrings

The same expansion can count every palindrome occurrence:

```python
def countSubstrings(s):
    total = 0

    def expand(left, right):
        nonlocal total

        while (
            left >= 0
            and right < len(s)
            and s[left] == s[right]
        ):
            total += 1
            left -= 1
            right += 1

    for center in range(len(s)):
        expand(center, center)
        expand(center, center + 1)

    return total
```

Repeated equal substrings at different positions count as different occurrences, as required by the standard “count palindromic substrings” problem.

## 6.5 Complexity

There are O(n) centres. In the worst case, expanding one centre takes O(n).

- Time: O(n²).
- Auxiliary space: O(1), excluding the returned substring.

Manacher's algorithm can solve longest palindromic substring in O(n), but expand-around-centre is usually simpler and often sufficient.

## 6.6 Substring vs subsequence

Do not confuse:

- Longest Palindromic **Substring**: contiguous; expand around centre.
- Longest Palindromic **Subsequence**: may skip characters; use string DP, often LCS with the reversed string.

**Invariant to remember:** each centre generates the palindromes whose symmetry is around that centre; expand only while the two boundary characters match.

---

# 7. Pattern 6 — String DP

## 7.1 When to use it

String DP is useful when a problem compares prefixes of two strings or asks about insertions, deletions, replacements, matching, or common subsequences.

The common state shape is:

> `dp[i][j]` describes the answer for prefixes of lengths `i` and `j`.

The exact transition depends on the allowed operations. Heavy LCS-family material also appears in the dedicated DP topic; this section connects the string-specific view.

## 7.2 Edit Distance: state design

Given `word1` and `word2`, find the minimum number of:

- Insertions.
- Deletions.
- Replacements.

Define:

> `dp[i][j]` = minimum operations to convert `word1[:i]` into `word2[:j]`.

Base cases:

\[
dp[i][0] = i
\]

To turn `i` characters into empty, delete all `i`.

\[
dp[0][j] = j
\]

To turn empty into `j` characters, insert all `j`.

## 7.3 Derive the transition

If final characters match:

\[
dp[i][j] = dp[i-1][j-1]
\]

No new edit is needed.

If they differ, consider:

- Delete from `word1`: `dp[i-1][j] + 1`.
- Insert into `word1`: `dp[i][j-1] + 1`.
- Replace: `dp[i-1][j-1] + 1`.

Take the minimum.

## 7.4 Implementation

```python
def minDistance(word1, word2):
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(m + 1):
        dp[i][0] = i

    for j in range(n + 1):
        dp[0][j] = j

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i - 1] == word2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            else:
                dp[i][j] = 1 + min(
                    dp[i - 1][j],      # delete
                    dp[i][j - 1],      # insert
                    dp[i - 1][j - 1]   # replace
                )

    return dp[m][n]
```

For `"horse"` → `"ros"`, the result is 3.

## 7.5 LCS connection

Longest Common Subsequence uses the same two-prefix state:

- If final characters match: diagonal + 1.
- Otherwise: maximum of dropping one side.

```text
match:    dp[i][j] = 1 + dp[i-1][j-1]
no match: dp[i][j] = max(dp[i-1][j], dp[i][j-1])
```

Other related problems include:

- Longest Palindromic Subsequence: LCS of a string and its reverse.
- Distinct Subsequences: count ways for one string to form another.
- Wildcard / Regex Matching: two indices plus pattern-specific transition rules.

For full recurrence derivations and space optimisation, see the dedicated DP notes.

## 7.6 Complexity and invariant

For two strings of lengths `m` and `n`:

- Time: O(mn).
- Space: O(mn), often reducible to O(min(m, n)) when only the final length/cost is needed.

**Invariant to remember:** `dp[i][j]` always refers to the first `i` and first `j` characters. Be consistent about prefix lengths versus zero-based character indices.

---

# 8. Pattern 7 — Prefix / Suffix Tricks

## 8.1 Longest Common Prefix

Given a list of strings, find the longest prefix shared by all of them.

Example:

```text
flower
flow
flight
```

Answer:

```text
fl
```

## 8.2 Sort and compare the extremes

Sort the strings lexicographically. The longest common prefix of all strings is the common prefix of the lexicographically smallest and largest strings.

Why?

If all strings are sorted, the first and last strings are the two extremes. Any prefix shared by every string must be shared by both extremes. Conversely, if the extremes share a prefix, every string between them in sorted order also begins with that prefix.

```python
def longestCommonPrefix(strs):
    if not strs:
        return ""

    strs = sorted(strs)
    first = strs[0]
    last = strs[-1]

    i = 0

    while (
        i < min(len(first), len(last))
        and first[i] == last[i]
    ):
        i += 1

    return first[:i]
```

The key is comparing the extremes, not comparing every string with every other string.

## 8.3 Vertical scan alternative

If sorting is not desirable, compare each character position across every word until a mismatch or the end of a word.

```python
def longestCommonPrefixVertical(strs):
    if not strs:
        return ""

    for i in range(len(strs[0])):
        char = strs[0][i]

        for word in strs[1:]:
            if i >= len(word) or word[i] != char:
                return strs[0][:i]

    return strs[0]
```

The vertical scan is O(total characters examined) and does not reorder the input.

## 8.4 Prefix queries at scale

If many queries ask whether words begin with a prefix, a trie may be more suitable than repeatedly scanning a list.

The prefix trick and trie are related but solve different workloads:

- One longest-common-prefix query: sort and compare extremes or scan vertically.
- Many prefix queries against a large dictionary: trie.

## 8.5 Complexity

For `n` strings with total character count `S`:

- Sorting method: O(n log n) string comparisons, with comparison cost depending on common-prefix lengths; then O(L) scan of the extremes.
- Vertical scan: O(S) worst-case character work.
- Trie construction: O(S) time; each prefix query O(L).

**Invariant to remember:** after sorting, the extreme strings bound the common prefix of the entire set.

---

# 9. How the Seven Patterns Connect

| Pattern | Main state | Typical question |
|---|---|---|
| Two Pointers | Left and right indices | Compare symmetric characters |
| Sliding Window | Current contiguous range + counts | Longest/shortest substring satisfying a condition |
| Hashing | Frequency map or character mapping | Anagram, isomorphism, frequency grouping |
| String Matching | Pattern/text indices + prefix/hash information | Find a pattern efficiently |
| Palindrome | Centre and expansion boundaries | Longest or count palindromic substrings |
| String DP | Two prefix lengths | Edit, convert, match, common subsequence |
| Prefix / Suffix | Shared prefix or suffix information | Longest common prefix, repeated prefix queries |

## 9.1 Substring vs subsequence: the important split

| Property | Substring | Subsequence |
|---|---|---|
| Contiguous? | Yes | No |
| Can skip characters? | No | Yes |
| Typical patterns | Sliding window, expand-around-centre, KMP | DP, two pointers |
| Example in `"ABCDE"` | `"BCD"` | `"ACE"` |

If the problem says “longest common substring”, it is not the LCS recurrence for subsequences. The state transition changes because contiguity must be preserved.

## 9.2 Sliding window vs two pointers

A sliding window is a specialised two-pointer technique:

- Both pointers usually move in the same direction.
- They maintain a contiguous range.
- Counts or other state summarise the window.

Opposite-end palindrome pointers are different: they compare symmetric positions and move inward.

---

# 10. Problem → Pattern Cross-References

| Problem | Home pattern | Why it belongs there / related idea |
|---|---|---|
| Valid Palindrome | Two Pointers | Compare characters from both ends |
| Reverse String | Two Pointers | Swap symmetric positions |
| Valid Palindrome II | Two Pointers | On first mismatch, test skipping one side |
| Longest Substring Without Repeating Characters | Sliding Window | Dynamic window with last-seen map |
| Minimum Window Substring | Sliding Window | Expand until valid, then shrink |
| Permutation in String | Sliding Window + Frequency | Fixed window equal to pattern length |
| Find All Anagrams in a String | Sliding Window + Hashing | Fixed-size frequency comparison |
| Longest Substring with At Most K Distinct | Sliding Window | Dynamic count map |
| Valid Anagram | Hashing | Compare character frequencies |
| Group Anagrams | Hashing | Frequency signature as dictionary key |
| Isomorphic Strings | Hashing | Enforce a one-to-one character mapping |
| Sort Characters by Frequency | Hashing | Count then order by frequency |
| Find Pattern in Text | String Matching | KMP / Rabin-Karp / Z |
| Shortest Palindrome | String Matching | KMP LPS on string + separator + reverse |
| Longest Happy Prefix | String Matching | Final LPS value |
| Longest Palindromic Substring | Palindrome | Expand around odd/even centres |
| Count Palindromic Substrings | Palindrome | Expand around every centre |
| Count Palindromic Subsequences | String DP / Interval DP | Non-contiguous subsequence state |
| Edit Distance | String DP | Two-prefix DP with insert/delete/replace |
| Longest Common Subsequence | String DP | Match or skip final characters |
| Longest Common Prefix | Prefix / Suffix | Sort and compare lexicographic extremes |

## 10.1 Cross-topic references retained from the source

- Heavy two-string DP (LCS, Edit Distance, Distinct Subsequences, Wildcard/Regex) belongs in the dedicated `DP` notes; this file explains the string-facing connection.
- Longest Palindromic Substring belongs here under expand-around-centre; Longest Palindromic Subsequence belongs under DP.
- Trie is the preferred home for repeated prefix queries at scale and multi-word search; see the separate Trie notes.
- Implement Atoi and reverse-words problems may be housed in other topic notes depending on the chosen study taxonomy.

---

# 11. String Problem Decision Flow

```mermaid
flowchart TD
    A([String Problem]) --> B{What is the relationship?}
    B -->|Compare ends / reverse| C[Two Pointers]
    B -->|Contiguous substring| D{Fixed length?}
    D -->|Yes| E[Fixed Sliding Window + Frequency]
    D -->|No| F[Dynamic Sliding Window]
    B -->|Anagram / frequency / mapping| G[Hashing]
    B -->|Pattern inside text| H[KMP / Rabin-Karp / Z]
    B -->|Palindrome| I{Substring or subsequence?}
    I -->|Substring| J[Expand Around Centre]
    I -->|Subsequence| K[String DP]
    B -->|Two strings / edit / common| L[String DP]
    B -->|Common prefix| M[Sort Extremes or Vertical Scan]
    B -->|Many prefix queries| N[Trie]
```

---

# 12. Repeatable Method for Solving String Problems

1. **Clarify the unit:** Is the problem about a character, substring, subsequence, prefix, or full string?
2. **Clarify character rules:** Case-sensitive? ASCII or Unicode? Ignore punctuation? Are duplicates significant?
3. **Look for contiguity:** If a valid range must stay contiguous, consider sliding window.
4. **Look for symmetry:** If positions from both ends must agree, consider two pointers or palindrome centres.
5. **Look for multiset equality:** Use frequency counts for anagrams.
6. **Look for repeated matching:** KMP, Z, or rolling hash can avoid rechecking the same characters.
7. **For two-string optimisation, define prefix states:** `dp[i][j]` should describe exactly which prefixes are involved.
8. **Dry run boundaries:** Empty string, one character, repeated characters, pattern longer than text, and all-equal input.
9. **Analyse copied substrings:** In Python, slicing creates a new string and costs time proportional to slice length.

---

# 13. Final Mental Models

1. **Strings are indexed sequences:** many array techniques transfer directly.
2. **Two pointers compare ends:** useful for palindrome and in-place reversal logic.
3. **Sliding windows maintain contiguous ranges:** fixed windows suit anagram search; dynamic windows suit variable-length constraints.
4. **Frequency maps ignore order:** anagrams are equal multisets of characters.
5. **KMP remembers prefix/suffix structure:** mismatch does not require restarting.
6. **Palindrome centres are characters and gaps:** there are `2n-1` candidate centres.
7. **String DP compares prefixes:** two indices usually define the subproblem.
8. **Longest Common Prefix has useful extremes:** after sorting, compare only the first and last strings.
9. **A trie handles repeated prefix queries:** use the separate Trie notes when prefix structure is central.

> **The unifying move for string problems:** decide whether the problem is about positions, a contiguous range, character frequencies, prefix matching, symmetry, or two-prefix relationships. That classification usually reveals the correct pattern.

