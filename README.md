# Reflection – AI Number Program Lab

##  Student Name:
Abu Koroma

##  GitHub Repository Link:
https://github.com/abkoroma/unit8_lab2.git

## Iteration 1

What the AI code does:
-The AI guessed that findResult should add up all the numbers in the array and return the total.

Tests passed/failed:
- 1 passed (testSingleValue) and 3 failed. testBasicArray returned 26 instead of 9, testNegativeNumbers returned -64 instead of -1, and testEmptyArray returned 0 instead of Integer.MIN_VALUE.

What surprised you:
- The prompt only gave a method name and signature, so the AI had to guess the purpose. I was surprised that a single test passed only by coincidence, because the sum of one number is that number.

Commit message:
- Iteration 1: AI-generated implementation

---

## Iteration 2

What changed:
- I asked for the largest integer in an array, so the code changed from adding every value to comparing values and keeping the biggest one, starting with the first element.

What improved:
- testBasicArray and testNegativeNumbers now pass, so 3 of 4 tests passed, up from 1.

What still failed and why:
- testEmptyArray failed with an ArrayIndexOutOfBoundsException, because the code reads values[0] and an empty array has no first element.

Commit message:
- Iteration 2: largest value implementation

---

## Iteration 3

Final behavior:
- findResult returns the largest integer in the array and returns Integer.MIN_VALUE when the array is empty.

What was fixed:
- I added a check at the start of the method that returns Integer.MIN_VALUE if values.length is 0, which stops the code from reading a missing first element.

What you learned:
- A clear prompt matters, and a method can look correct but still fail on edge cases such as empty arrays and negative numbers. Tests found the problem that the AI code missed.

Commit message:
- Iteration 3: final version passing all tests

---

## Final Reflection

- How did AI responses change across prompts?
  - The first prompt only gave a method name, so the AI guessed and produced the wrong behavior. The second prompt described the goal, and the code mostly worked. The third prompt named the exact edge case, and the code passed every test. More specific prompts gave more accurate code.
- How did testing affect your changes?
  - Each failing test told me what to ask the AI next. The sum results showed the purpose was wrong, and the empty-array exception showed the missing edge case. Without the tests I might have trusted code that crashed on empty input.
- What did version control help you understand?
- Each commit saved one step, so I could see how the code improved from 1 passing test to 4 and compare each version with the one before it.