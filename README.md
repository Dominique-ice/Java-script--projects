# JavaScript Learning Journey

CS student at UNN documenting my journey from JavaScript fundamentals to backend development while building the foundation for a career in cybersecurity.

Every project in this repository documents a new concept or skill I've learned as I grow as a developer.Built entirely from my oppoA15s 📱.

Follow my progress on X:
https://x.com/Dominique_ice


## Projects

### js-functions-lab.js
Four JavaScript functions built during the Functions 
section of FreeCodeCamp:
- booWho — checks if a value is a boolean primitive
- maskEmail — masks the username of any email address
- getLoanMessage — checks loan eligibility based on 
  annual income and credit score
- convertCtoF — converts Celsius to Fahrenheit
Added: May 29, 2026
### calculator.js
A command-line calculator with four arithmetic operations:
- calculateSum — adds two numbers
- calculateDifference — subtracts two numbers
- calculateProduct — multiplies two numbers
- calculateQuotient — divides two numbers with division by zero protection

Added: June 29, 2026
## blackjack-card-counter.js

A Blackjack card counter built as part of FreeCodeCamp's JavaScript Algorithms and Data Structures course.

### Concepts practiced

- switch statements
- fall-through cases
- conditional logic
- functions
- variables

Added: July 1, 2026


## nested-conditionals-lab.js

Three JavaScript functions built during the Functions section of FreeCodeCamp, focused on nested if/else logic:

- isLeapYear — checks if a year is a leap year using nested conditionals
- truncateString — shortens a string to a given length and appends "..."
- confirmEnding — checks if a string ends with a given target string without using .endsWith()

### Concepts practiced
- Nested if/else statements
- Modulus operator (%)
- String slicing (.slice())
- Boolean return values
- Template literals

Added: July 2, 2026


## lunch-picker.js

Six JavaScript functions built during the Arrays section of FreeCodeCamp, focused on array manipulation:

- addLunchToEnd — adds an item to the end of an array
- addLunchToStart — adds an item to the start of an array
- removeLastLunch — removes and returns the last item, with empty-array handling
- removeFirstLunch — removes and returns the first item, with empty-array handling
- getRandomLunch — selects and logs a random item from the array
- showLunchMenu — displays all items in the array as a readable list

### Concepts practiced
- Array methods: push, pop, shift, unshift, join
- Random selection with Math.random() and Math.floor()
- Empty-array conditional handling
- Functions with side effects and return values

Added: July 3, 2026

## sentenceAnalyzer.js

Four JavaScript functions built during the Loops section of FreeCodeCamp, focused on analyzing text character by character:

- getVowelCount — counts vowels in a sentence, case-insensitive
- getConsonantCount — counts consonants, excluding vowels and spaces
- getPunctuationCount — counts punctuation marks using regex to exclude letters and spaces
- getWordCount — splits sentence into words, handles empty and space-only string edge cases

**Concepts practiced**
- for...of loops over strings
- Array/string .includes() for membership checks
- Regex pattern matching (/[a-z]/i.test())
- .split() and .filter() for word counting
- Edge case handling (empty strings, whitespace-only input)

Added: September 7, 2026


## wordCounter.js

Two JavaScript functions built during the Loops section of FreeCodeCamp, introducing for...of loops:

- printCharacters — logs each character of a string using a for...of loop
- getMatchedWordCount — counts how many times a target word appears in an array of words

**Concepts practiced**
- for...of loops over strings and arrays
- Loop-scoped variables vs persistent counters
- Correct placement of return statements relative to loop scope
- Template literals for debugging output

Added: September 2, 2026

### trafficLightSequencer.js

Two JavaScript functions built during the Loops section of FreeCodeCamp, focused on simulating configurable traffic light cycles:

- runSequence — logs phase transitions across cycles, with fault detection and invalid-duration handling
- generateTimeline — computes cumulative elapsed time across cycles, ignoring all validation

### Concepts practiced

- Nested for and for...of loops
- Early returns to halt execution (return vs break)
- Object/array property validation
- Template literals for formatted logging

Added: September 25, 2026

### missionControlRoster.js

Six JavaScript functions built during the Loops section of FreeCodeCamp, focused on managing a crew roster:

- addCrewMember — checks for duplicate IDs before pushing a new member
- swapCrewMembers — swaps two members' positions without mutating the original array
- sortByPriorityDescending — sorts a crew array by priority using bubble sort
- getEVAReadyCrew — filters EVA-eligible members and returns them sorted by priority
- chunkCrew — splits a crew array into fixed-size chunks using .slice()
- printCrewSummary — logs crew names sorted by priority, without mutating the original array

### Concepts practiced

- Mutation vs. cloning (.slice()/.splice())
- Bubble sort implementation
- Filter + sort pipelines
- Array chunking

Added: September 25, 2026

### factorialCalculator.js
A JavaScript function built during the Loops section of FreeCodeCamp that calculates the factorial of a number between 1 and 20:

- `factorialCalculator` multiplies a running product by every integer from 1 up to the input, then returns it

Example output: `Factorial of 15 is 1307674368000`

Concepts practiced
- `for` loop structure: start, condition, step
- Running product with `*=`, starting `result` at 1
- Correct placement of `return` outside the loop
- Template literals
- Edge cases: `0` returns 1 (correct, no special case needed); negative numbers also return 1, which is wrong, so input validation is still to do

Added: December 7, 2026

### repeatStringNumTimes.js
A JavaScript function built during the Loops section of FreeCodeCamp that repeats a string a given number of times without using `.repeat()`:

- `repeatStringNumTimes` returns an empty string if the number is zero or negative, otherwise builds the result one copy at a time in a `for` loop

Concepts practiced
- Guard clause: checking bad input before doing any work
- Building a string with `+=`, starting from an empty string `""`
- Correct placement of `return` outside the loop
- Edge cases tested by hand: `2.5` returns `"abab"` (the loop never rounds), `"3"` works through type coercion, and `"abc"` returns `""` because it becomes `NaN` and every comparison with `NaN` is false
- Input validation for non-numbers is still to do

Added: December 8, 2026


### findLongestWordLength.js
A JavaScript function built during the Loops section of FreeCodeCamp that returns the length of the longest word in a sentence:

- `findLongestWordLength` splits the sentence into an array of words, then loops through them, keeping a running maximum

Concepts practiced
- Breaking a problem into steps: split, set a starting value, loop and compare, return
- `.split(" ")` to turn a string into an array of words
- `for...of` loop over an array
- Running maximum: `maxLength` starts at `0` and is replaced only when a word is longer
- Correct placement of `return` outside the loop
- Edge cases tested by hand: `""` returns `0`, `"a  b"` returns `1`, `"  hello"` returns `5`, and a single word with no spaces returns `5`. Splitting on spaces creates empty "words" of length 0, but starting at zero means they never win

Added: December 9, 2026
