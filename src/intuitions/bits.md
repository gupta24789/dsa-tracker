# Bit Manipulation — Detailed Intuition Methodology

> **How to use these notes**
>
> Think of an integer as a sequence of binary switches. Bit manipulation changes or inspects those switches directly. The most useful ideas are XOR cancellation, bit masks, removing or isolating the lowest set bit, subset representation, and exponentiation by squaring.
>
> These notes preserve the six source patterns: XOR Magic, Check/Set/Clear/Toggle, Power of 2 Tricks, Bitmask for Subsets, Bit Tricks for Math, and XOR in Arrays.

---

# 1. What Is Bit Manipulation?

## 1.1 The intuition

A number can be represented in binary. Each bit is either:

- `0`: OFF.
- `1`: ON.

For example:

```text
13 = 1101₂
```

From right to left:

```text
bit index:  3 2 1 0
bit value:  1 1 0 1
place:      8 4 2 1
```

Therefore:

\[
13 = 8 + 4 + 1
\]

Bit manipulation lets us operate on these individual positions using AND, OR, XOR, NOT, and shifts.

## 1.2 Core bit operations

| Operation | Python operator | Meaning |
|---|---|---|
| AND | `&` | 1 only if both bits are 1 |
| OR | `\|` | 1 if at least one bit is 1 |
| XOR | `^` | 1 if bits are different |
| NOT | `~` | Flip bits (Python uses signed, arbitrary-precision integers) |
| Left shift | `<<` | Shift bits left |
| Right shift | `>>` | Shift bits right |

Example using 5 and 3:

```text
5 = 101
3 = 011
```

```text
AND: 101 & 011 = 001 = 1
 OR: 101 | 011 = 111 = 7
XOR: 101 ^ 011 = 110 = 6
```

In Python:

```python
a = 5
b = 3

print(a & b)   # 1
print(a | b)   # 7
print(a ^ b)   # 6
```

## 1.3 Shifts

For non-negative integers:

```text
n << 1   # shift left by one bit; equivalent to n * 2
n >> 1   # shift right by one bit; equivalent to n // 2
```

More generally:

\[
n \ll k = n \times 2^k
\]

For non-negative integers:

\[
n \gg k = \left\lfloor\frac{n}{2^k}\right\rfloor
\]

Python integers have arbitrary precision, so left shifts do not overflow at a fixed 32-bit boundary. Many languages use fixed-width integer types, so overflow and signed-shift behaviour may differ.

## 1.4 Python's `~` needs special care

In a fixed-width bit diagram, NOT flips every bit in that width.

Python integers are signed and conceptually have an unbounded sign extension. Therefore:

```python
print(~5)  # -6 in Python
```

For a specific bit position, use a mask:

```python
n = 13
i = 2
mask = 1 << i
cleared = n & ~mask
```

This clears bit `i` while leaving other bits unchanged.

When you need explicitly fixed-width behaviour, apply a width mask such as `(1 << width) - 1`.

---

# 2. Pattern 1 — XOR Magic

## 2.1 XOR properties

XOR has three properties that make it extremely useful:

### A number XOR itself is zero

\[
a \oplus a = 0
\]

### XOR with zero leaves the number unchanged

\[
a \oplus 0 = a
\]

### XOR is commutative and associative

\[
a \oplus b = b \oplus a
\]

\[
(a \oplus b) \oplus c = a \oplus (b \oplus c)
\]

These properties let us reorder a long XOR expression so duplicate values cancel.

## 2.2 Find the single number

Given an array where every element appears exactly twice except one element, find the unique one.

Example:

```text
nums = [4, 1, 2, 1, 2]
```

XOR everything:

\[
4 \oplus 1 \oplus 2 \oplus 1 \oplus 2
\]

Reorder using commutativity and associativity:

\[
4 \oplus (1 \oplus 1) \oplus (2 \oplus 2)
\]

Pairs cancel to zero:

\[
4 \oplus 0 \oplus 0 = 4
\]

Implementation:

```python
def singleNumber(nums):
    result = 0

    for num in nums:
        result ^= num

    return result
```

- Time: O(n).
- Extra space: O(1).

This relies on every repeated value occurring exactly twice. If values occur three times, use a different pattern.

## 2.3 Find two numbers that appear once

Suppose every value appears twice except two values `a` and `b`.

XOR all values:

\[
xorAll = a \oplus b
\]

Because `a != b`, at least one bit differs. Isolate one differing bit:

\[
rightmostSetBit = xorAll \;\&\; (-xorAll)
\]

Now split all values into two groups based on that bit:

- Group 1 has that bit set.
- Group 2 has that bit clear.

The two unique values must land in different groups. Duplicate pairs always land in the same group and cancel within their group.

```python
def singleNumberIII(nums):
    xor_all = 0

    for num in nums:
        xor_all ^= num

    distinguishing_bit = xor_all & -xor_all

    first = 0
    second = 0

    for num in nums:
        if num & distinguishing_bit:
            first ^= num
        else:
            second ^= num

    return first, second
```

For negative integers, Python's bit operations still work with sign extension; the `xor_all != 0` condition is guaranteed when the two unique values differ. The partition by a differing bit remains valid.

## 2.4 XOR swap

The identity:

```python
a ^= b
b ^= a
a ^= b
```

swaps integer values without a temporary variable in a fixed-width bit model.

In normal Python code, tuple assignment is clearer:

```python
a, b = b, a
```

XOR swap is mainly a property demonstration. It should not be preferred for ordinary application code, and aliasing the same storage location can break the trick in low-level contexts.

## 2.5 Why XOR cancellation works

Because XOR is associative and commutative, the order of values does not matter. Each duplicate pair can be grouped next to itself:

```text
x ^ x = 0
```

Everything cancels except the values that do not have matching partners.

**Invariant to remember:** XOR accumulates parity of each bit. A bit remains set exactly when it appears an odd number of times among the inputs.

---

# 3. Pattern 2 — Check / Set / Clear / Toggle a Bit

## 3.1 Build a mask

To operate on bit position `i`, create:

```python
i = 2
mask = 1 << i
```

This produces a number with exactly bit `i` set.

For `i = 2`:

```text
1 << 2 = 0100₂
```

The four common operations use this mask.

## 3.2 Check bit i

Shift the target bit to the least-significant position, then AND with 1:

```python
n = 13
i = 1
is_set = (n >> i) & 1
```

Equivalent:

```python
n = 13
i = 1
is_set = (n & (1 << i)) != 0
```

## 3.3 Set bit i

OR with the mask:

```python
n = 13
i = 1
n = n | (1 << i)
```

Why? OR with 1 always produces 1; all other positions are ORed with 0 and stay unchanged.

## 3.4 Clear bit i

AND with the complement of the mask:

```python
n = 13
i = 2
n = n & ~(1 << i)
```

Why? At position `i`, the mask has 1, so its complement has 0. AND with 0 clears that bit. Other positions are ANDed with 1 and stay unchanged.

## 3.5 Toggle bit i

XOR with the mask:

```python
n = 13
i = 3
n = n ^ (1 << i)
```

Why? XOR with 1 flips a bit; XOR with 0 leaves it unchanged.

## 3.6 Example: n = 13 = 1101₂

Bit indices:

```text
bit:    3 2 1 0
value:  1 1 0 1
```

Check bit 1:

```text
(13 >> 1) & 1
= 0110 & 0001
= 0
```

Set bit 1:

```text
1101
OR 0010
= 1111 = 15
```

Clear bit 2:

```text
1101
AND 1011
= 1001 = 9
```

Toggle bit 3:

```text
1101
XOR 1000
= 0101 = 5
```

## 3.7 Useful helper functions

```python
def isBitSet(n, i):
    return ((n >> i) & 1) == 1


def setBit(n, i):
    return n | (1 << i)


def clearBit(n, i):
    return n & ~(1 << i)


def toggleBit(n, i):
    return n ^ (1 << i)
```

These functions assume `i >= 0`.

## 3.8 Odd/even check

The least-significant bit tells whether an integer is odd or even:

```python
n = 13
is_odd = (n & 1) == 1
```

- Even numbers end in binary `0`.
- Odd numbers end in binary `1`.

This works for negative integers in Python as well.

**Invariant to remember:** `1 << i` isolates the position you want. AND checks or clears, OR sets, XOR toggles.

---

# 4. Pattern 3 — Power of 2 and Lowest-Set-Bit Tricks

## 4.1 The key identity: `n & (n - 1)`

For a positive binary number, subtracting one:

- Clears its rightmost set bit.
- Changes all bits to the right of that bit to 1.

ANDing the original number with the decremented number removes exactly that rightmost set bit.

Example:

```text
n       = 1101 (13)
n - 1   = 1100 (12)
AND     = 1100 (12)
```

The rightmost set bit was removed.

## 4.2 Check whether a number is a power of two

A positive power of two has exactly one set bit:

```text
1   = 0001
2   = 0010
4   = 0100
8   = 1000
```

If exactly one bit is set, `n - 1` has all lower bits set and:

```text
n & (n - 1) == 0
```

Implementation:

```python
def isPowerOfTwo(n):
    return n > 0 and (n & (n - 1)) == 0
```

The `n > 0` check is essential. Zero also satisfies `n & (n-1) == 0`, but zero is not a power of two.

## 4.3 Count set bits: Brian Kernighan's algorithm

Each iteration removes one set bit:

```python
def countSetBits(n):
    if n < 0:
        raise ValueError("This implementation expects a non-negative integer")

    count = 0

    while n:
        n &= n - 1
        count += 1

    return count
```

For 13:

```text
1101 → 1100 → 1000 → 0000
```

Three iterations, so 13 has three set bits.

Time: O(number of set bits), at most O(B) for a B-bit number. Space: O(1).

Python also provides:

```python
n = 13
n.bit_count()  # 3
```

for non-negative integers (and returns the count of ones in the absolute value for negative integers).

## 4.4 Isolate the lowest set bit: `n & -n`

Two's-complement arithmetic gives:

```python
n = 12
lowest_set_bit = n & -n  # 4
```

Example:

```text
n       = 1100 (12)
-n      = ...0100
AND     = 0100 (4)
```

This isolates the least-significant 1-bit.

Uses:

- Split two unique numbers into groups.
- Find or remove the lowest set bit.
- Iterate over set bits.

## 4.5 Iterate through set bits

```python
def setBitPositions(n):
    if n < 0:
        raise ValueError("Expected a non-negative integer")

    positions = []

    while n:
        lowest = n & -n
        positions.append(lowest.bit_length() - 1)
        n &= n - 1

    return positions
```

Each iteration handles one set bit, so time is O(number of set bits).

**Invariant to remember:** `n & (n-1)` removes the lowest set bit; `n & -n` isolates it.

---

# 5. Pattern 4 — Bitmask for Subsets

## 5.1 The intuition

A subset is a collection of elements where each element is either:

- Included.
- Not included.

That is a yes/no decision for every element. A bit can represent each decision.

For an array of three elements:

```text
[A, B, C]
```

Use three bits:

```text
bit 2 → C
bit 1 → B
bit 0 → A
```

Every mask from `000` through `111` describes one subset.

## 5.2 Enumerate all subsets

For `n` elements, there are:

\[
2^n
\]

possible masks, ranging from `0` to `(1 << n) - 1`.

```python
def allSubsets(nums):
    n = len(nums)
    result = []

    for mask in range(1 << n):
        subset = []

        for i in range(n):
            if mask & (1 << i):
                subset.append(nums[i])

        result.append(subset)

    return result
```

For `[A, B, C]`:

| Mask | Binary | Subset |
|---:|---|---|
| 0 | 000 | `{}` |
| 1 | 001 | `{A}` |
| 2 | 010 | `{B}` |
| 3 | 011 | `{A, B}` |
| 4 | 100 | `{C}` |
| 5 | 101 | `{A, C}` |
| 6 | 110 | `{B, C}` |
| 7 | 111 | `{A, B, C}` |

## 5.3 Basic mask operations

```python
n = 3
mask = 0b101
i = 1

# Is element i included?
included = (mask & (1 << i)) != 0

# Add element i.
new_mask = mask | (1 << i)

# Remove element i.
new_mask = mask & ~(1 << i)

# Number of selected elements.
selected_count = mask.bit_count()

# All elements selected.
full_mask = (1 << n) - 1
```

## 5.4 Enumerate only the set bits

Rather than check every position, repeatedly isolate and remove the lowest set bit:

```python
def elementsInMask(nums, mask):
    result = []

    while mask:
        bit = mask & -mask
        index = bit.bit_length() - 1

        result.append(nums[index])
        mask &= mask - 1

    return result
```

This takes O(number of set bits) time.

## 5.5 Connection to Bitmask DP

When `n` is small, the mask itself can be the DP state:

```text
dp[mask] = best answer after choosing exactly this subset
```

If the future also depends on a current position, include that too:

```text
dp[mask][last] = best answer after visiting mask and ending at last
```

This is used by assignment problems and Travelling Salesperson DP. See the separate DP notes for the state and transition patterns.

## 5.6 Complexity

- Number of subsets: O(2ⁿ).
- Building each subset by checking all bits: O(n) work per subset.
- Total time: O(n × 2ⁿ), excluding the output-size cost.
- Auxiliary space: O(n) for one subset; total result storage is exponential.

**Invariant to remember:** bit `i` records whether element `i` belongs to the current subset; each integer mask represents exactly one subset.

---

# 6. Pattern 5 — Bit Tricks for Math

## 6.1 Fast exponentiation by squaring

Compute:

\[
x^n
\]

The naive method multiplies `x` by itself `n` times, taking O(n) multiplications.

But exponentiation can be decomposed by the exponent's binary bits.

If the exponent is even:

\[
x^n = (x^2)^{n/2}
\]

If it is odd:

\[
x^n = x \times x^{n-1}
\]

Repeatedly square the base and halve the exponent. Multiply into the result whenever the current exponent is odd.

## 6.2 Iterative implementation

```python
def fastPow(x, n):
    if n < 0:
        if x == 0:
            raise ZeroDivisionError("Zero cannot have a negative exponent")

        x = 1 / x
        n = -n

    result = 1

    while n > 0:
        if n & 1:
            result *= x

        x *= x
        n >>= 1

    return result
```

For `2^10`:

```text
10 = 1010₂
```

- Bit 0 is 0: do not multiply result; square base.
- Exponent becomes 5.
- Bit 0 is 1: multiply result by current base.
- Continue squaring and shifting.
- The result becomes 1024.

The number of iterations is O(log n).

## 6.3 Modular exponentiation

When numbers become very large, a problem may ask for:

\[
x^n \bmod M
\]

Apply modulo after each multiplication to keep values small:

```python
def modPow(x, n, mod):
    if n < 0:
        raise ValueError("This version expects a non-negative exponent")
    if mod <= 0:
        raise ValueError("Modulus must be positive")

    x %= mod
    result = 1 % mod

    while n:
        if n & 1:
            result = (result * x) % mod

        x = (x * x) % mod
        n >>= 1

    return result
```

For a negative exponent modulo `mod`, a modular inverse is required, and it exists only when `x` and `mod` are coprime. That is a separate condition.

## 6.4 Multiplication and division by powers of two

For non-negative integers:

```python
n = 5
k = 1
n << k   # 10
n >> k   # 2
```

Odd/even:

```python
n = 5
n & 1  # 1 means odd
```

This checks the lowest bit without using `% 2`.

## 6.5 Divide Two Integers using shifts

The idea is to subtract the largest shifted divisor that fits into the remaining dividend.

For each shift from high to low:

- Check whether `divisor << shift` fits.
- Subtract it.
- Set that quotient bit.

```python
def divide(dividend, divisor):
    if divisor == 0:
        raise ZeroDivisionError("Division by zero")

    sign = -1 if (dividend < 0) ^ (divisor < 0) else 1
    a = abs(dividend)
    b = abs(divisor)

    quotient = 0

    for shift in range(a.bit_length() - b.bit_length(), -1, -1):
        candidate = b << shift

        if candidate <= a:
            a -= candidate
            quotient |= 1 << shift

    quotient *= sign

    # LeetCode 29 signed 32-bit range.
    return min(max(quotient, -2**31), 2**31 - 1)
```

This implementation follows truncation toward zero because it divides absolute values and applies the sign afterward. The final clamp is specifically for the signed 32-bit constraints of the common interview problem; remove it for a general arbitrary-precision integer division helper.

**Invariant to remember:** exponentiation and shift-based division work by processing binary place values from large to small, reducing the exponent or remaining dividend at each step.

---

# 7. Pattern 6 — XOR in Arrays

## 7.1 XOR from 1 to n

The cumulative XOR:

\[
X(n) = 1 \oplus 2 \oplus \dots \oplus n
\]

follows a cycle based on `n % 4`:

| `n % 4` | XOR from 1 to n |
|---:|---|
| 0 | `n` |
| 1 | `1` |
| 2 | `n + 1` |
| 3 | `0` |

Why does it cycle? XORing four consecutive values in this sequence follows a repeating pattern because:

```text
x ^ (x+1) ^ (x+2) ^ (x+3)
```

cancels into the repeating residue classes. The four possible endings produce the table above.

```python
def xorFrom1ToN(n):
    if n < 0:
        raise ValueError("n must be non-negative")

    remainder = n % 4

    if remainder == 0:
        return n
    if remainder == 1:
        return 1
    if remainder == 2:
        return n + 1
    return 0
```

This returns 0 for `n = 0`, as expected for an empty XOR range.

## 7.2 XOR of a range [L, R]

Let:

\[
X(n) = 1 \oplus 2 \oplus \dots \oplus n
\]

Then:

\[
L \oplus (L+1) \oplus \dots \oplus R
= X(R) \oplus X(L-1)
\]

Why? The prefix from 1 through `L-1` appears twice when XORing the two prefix results and cancels:

```text
X(R)       = 1 ^ 2 ^ ... ^ (L-1) ^ L ^ ... ^ R
X(L - 1)   = 1 ^ 2 ^ ... ^ (L-1)
XOR both   = L ^ ... ^ R
```

```python
def xorRange(left, right):
    if left < 0 or right < left:
        raise ValueError("Require 0 <= left <= right")

    prefix_left = xorFrom1ToN(left - 1) if left > 0 else 0
    prefix_right = xorFrom1ToN(right)

    return prefix_right ^ prefix_left
```

This version supports ranges starting at zero.

## 7.3 Connection to prefix sums

This is analogous to range sums:

```text
range_sum(L, R) = prefix_sum(R) - prefix_sum(L - 1)
```

For XOR, the inverse operation is XOR itself:

```text
range_xor(L, R) = prefix_xor(R) ^ prefix_xor(L - 1)
```

Because `x ^ x = 0`, XOR removes the shared prefix.

**Invariant to remember:** prefix XOR contains every value from the beginning through the index; XORing two prefixes cancels their shared portion.

---

# 8. Additional High-Value Bit Tricks

## 8.1 Check whether two integers have opposite signs

For fixed-width signed representations, the sign bit can be inspected. In Python, a direct comparison is clearer:

```python
a, b = -4, 7
opposite_signs = (a < 0) != (b < 0)
```

Avoid relying on fixed-width sign-bit tricks in Python unless the integer width is explicitly masked.

## 8.2 Minimum bit flips to convert A to B

A bit needs flipping exactly where the two numbers differ.

XOR marks those positions:

```python
def minBitFlips(start, goal):
    return (start ^ goal).bit_count()
```

Example:

```text
start = 10 = 1010
goal  =  7 = 0111
XOR         1101
```

There are three differing bits, so the answer is 3.

## 8.3 Count set bits from 0 through n

The relation:

\[
bits[i] = bits[i >> 1] + (i \& 1)
\]

comes from removing the least-significant bit:

- `i >> 1` is the remaining higher-bit pattern.
- `i & 1` says whether the removed final bit was 1.

```python
def countBits(n):
    result = [0] * (n + 1)

    for i in range(1, n + 1):
        result[i] = result[i >> 1] + (i & 1)

    return result
```

Time O(n), space O(n).

## 8.4 Single Number II: every other number appears three times

If every value appears three times except one, XOR cancellation alone does not work because:

```text
a ^ a ^ a = a
```

Instead, count each bit modulo 3. The unique number's set bits remain.

For signed 32-bit integers:

```python
def singleNumberII(nums):
    result = 0

    for bit in range(32):
        count = 0

        for num in nums:
            count += (num >> bit) & 1

        if count % 3:
            result |= 1 << bit

    # Convert from unsigned 32-bit representation to signed.
    if result >= (1 << 31):
        result -= (1 << 32)

    return result
```

Time O(32n), which is O(n) for fixed width; extra space O(1).

This assumes the intended values fit in signed 32-bit integers.

---

# 9. How the Six Patterns Connect

| Pattern | Core idea | Typical problems |
|---|---|---|
| XOR Magic | Duplicate pairs cancel; isolate differing bits | Single Number, two unique numbers |
| Check / Set / Clear / Toggle | Build a mask for one position | Flags, odd/even, bit state |
| Power of 2 tricks | Remove or isolate the lowest set bit | Power of Two, count set bits |
| Bitmask subsets | Encode inclusion decisions in an integer | Power Set, subset DP |
| Bit tricks for math | Process exponent/division by binary place values | Fast Power, Divide Two Integers |
| XOR in Arrays | Prefix XOR cancellation | Range XOR |

---

# 10. Problem → Pattern Cross-References

| Problem | Home pattern | Why it belongs there / related idea |
|---|---|---|
| Single Number | XOR Magic | XOR pairs cancel |
| Single Number II | XOR Magic / Bit Counts | Count each bit modulo 3 |
| Single Number III | XOR Magic | Split by a bit where the two unique values differ |
| Minimum Bit Flips | Power of 2 / Count Set Bits | Count ones in `start ^ goal` |
| Power of Two | Power of 2 Tricks | One set bit iff `n > 0` and `n & (n-1) == 0` |
| Number of 1 Bits | Power of 2 Tricks | Brian Kernighan removes one set bit per iteration |
| Counting Bits | Power of 2 Tricks / DP | `bits[i] = bits[i >> 1] + (i & 1)` |
| Subsets / Power Set | Bitmask for Subsets | Each bit represents inclusion |
| Travelling Salesperson | Bitmask DP | Mask records visited cities; current city is another state |
| Assignment Problem | Bitmask DP | Mask records assigned tasks |
| Pow(x, n) | Bit Tricks for Math | Exponentiation by squaring |
| Divide Two Integers | Bit Tricks for Math | Shifted divisor builds quotient bits |
| XOR Queries of a Subarray | XOR in Arrays | Prefix XOR cancels the shared prefix |
| Maximum XOR of Two Numbers | Trie topic + XOR | Binary trie greedily chooses the opposite bit |

## 10.1 Cross-topic homes retained from the source

- Power Set is primarily taught under Recursion (pick/no-pick); bitmask iteration is an alternative representation.
- Pow(x, n) is also taught under Recursion (fast exponentiation); this file focuses on the binary-bit interpretation.
- Maximum XOR pair belongs under Trie for the binary-trie optimisation; XOR properties are the prerequisite here.

---

# 11. Bit Manipulation Decision Flow

flowchart TD
    A(["Bit Manipulation Problem"]) --> B{"What do you need to do?"}

    B --> C["Find one unique number"]
    B --> D["Find two unique numbers"]
    B --> E["Inspect or modify a bit"]
    B --> F["Check power of two or count bits"]
    B --> G["Generate all subsets"]
    B --> H["Perform fast exponentiation or division"]
    B --> I["Calculate range XOR"]
    B --> J["Find maximum XOR pair"]

    C --> C1["XOR all array elements"]
    D --> D1["XOR all elements and split using a set bit"]

    E --> E1["Create a bit mask"]
    E1 --> E2["Check a bit using AND"]
    E1 --> E3["Set a bit using OR"]
    E1 --> E4["Clear a bit using AND NOT"]
    E1 --> E5["Toggle a bit using XOR"]

    F --> F1["Use n AND n minus 1"]

    G --> G1["Generate masks from zero to 2 power n minus 1"]

    H --> H1["Process binary place values using shifts"]

    I --> I1["Use prefix XOR and the modulo 4 pattern"]

    J --> J1["Use a Binary Trie and prefer the opposite bit"]

---

# 12. Repeatable Method for Solving Bit Problems

1. **Write the binary representation.** Small examples often reveal the pattern.
2. **Identify the target bit property.** Is it checking parity, toggling a flag, counting ones, or comparing two numbers?
3. **Choose the mask.** For bit `i`, start with `1 << i`.
4. **Use the right operator.** AND checks/filters; OR sets; XOR toggles or cancels.
5. **For XOR cancellation, verify the multiplicity condition.** Twice, thrice, and two unique values require different strategies.
6. **For `n & (n-1)`, remember the domain.** The power-of-two test needs `n > 0`; the simple Kernighan loop is normally used for non-negative values.
7. **For subset masks, count the state space.** `2^n` is feasible only for small `n`.
8. **For fast power, process exponent bits.** Multiply on set bits, square the base, shift the exponent.
9. **Check integer-width assumptions.** Python integers are arbitrary precision; C/C++ integer operations are typically fixed-width.
10. **Dry run with leading zeros shown.** A fixed-width binary view helps when reasoning about a particular bit position.

---

# 13. Final Mental Models

1. **AND filters:** a bit survives only if both sides have 1.
2. **OR sets:** a bit becomes 1 if either side has 1.
3. **XOR compares or cancels:** equal bits produce 0; different bits produce 1.
4. **`n & (n-1)` removes the lowest set bit.**
5. **`n & -n` isolates the lowest set bit.**
6. **A mask is a yes/no vector:** bit `i` represents whether element `i` is selected.
7. **Bitmask DP is subset DP:** add other state dimensions when the future depends on them.
8. **Fast exponentiation reads the exponent in binary:** square and multiply only when a bit is set.
9. **Range XOR uses prefix cancellation:** shared values disappear because `x ^ x = 0`.
10. **Width matters:** Python's negative integer behaviour differs from fixed-width machine integer diagrams.

> **The unifying move for bit problems:** express the condition as a property of individual bit positions, then choose the operator that checks, sets, clears, toggles, or combines those positions.

