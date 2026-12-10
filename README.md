# Ondo

Solution to a coding assessment for Ondo, written in Go. The task (full text
in [Question.md](Question.md)): given a string containing a mix of ordinary
words and palindromes, return the length of the nth palindrome counting from
the end, or `-1` if there is no such palindrome.

## How it works

The solution lives in [`palindromes/palindrome.go`](palindromes/palindrome.go):

- `Ispalindrome(word)` compares characters from both ends towards the middle.
- `FindPalindromesInString(s)` splits the string on spaces and walks the words
  backwards, collecting the palindromes, so the result is already ordered
  "from the last".
- `GetLengthOfNthPalindromeFromLast(s, n)` returns the length of entry `n-1`
  of that list, or `-1` if `n` is larger than the number of palindromes.

The pseudocode in the question has no `n` parameter although the examples need
one, so it was added. Comments at the bottom of `palindrome.go` record the
alternatives that were tried (single-pass splitting, dynamic versus
pre-allocated slices) and the timings that decided between them.
[`timer/timer.go`](timer/timer.go) is the small helper used for those timings;
its call sites are commented out.

Things to know about the behaviour:

- Words are split on a single space only, so punctuation stays attached:
  `with.` is not a palindrome.
- Single-character words count as palindromes (`a` in the example string).
- Comparison is byte-wise and case-sensitive.

## Run

Requires Go 1.22 or newer. There are no third-party dependencies.

```
go run main.go
```

`main.go` runs the first example from the question with `n = 3` and prints:

```
9
```

## Test

```
go test -v -cover ./...
```

```
=== RUN   TestGetLengthOfNthPalindromeFromLast
--- PASS: TestGetLengthOfNthPalindromeFromLast (0.00s)
=== RUN   TestIspalindrome
--- PASS: TestIspalindrome (0.00s)
=== RUN   TestFindPalindromesInString
--- PASS: TestFindPalindromesInString (0.00s)
PASS
coverage: 100.0% of statements
ok  	ondo/palindromes	0.002s	coverage: 100.0% of statements
```

The same tests run in GitHub Actions on pushes and pull requests to `main`
(`.github/workflows/test.yml`).

## Layout

```
main.go                         runs the worked example
palindromes/palindrome.go       the solution, with design notes
palindromes/palindrome_test.go  tests based on the examples in the question
timer/timer.go                  timing helper used while benchmarking
Question.md                     the assessment brief
```
