# Verification-Centered AI Guidance: Supplementary Materials

Supplementary materials for the paper *Programming Beyond Code Generation: A Verification-Centered Python Pedagogy for First-Year Non-IT Students* (IEEE EDUCON 2027).

The study took place in an online introductory Python course for first-year non-computing students. Both groups had the same course materials, assignments, ChatGPT access, assessment criteria, and oral defenses. Only the experimental group received the written AI-use guidance described below.

Contents:

1. [Example assignment](#1-example-assignment)
2. [Written AI-use guidance for the experimental group](#2-written-ai-use-guidance-for-the-experimental-group)
3. [Student questionnaire](#3-student-questionnaire)

All materials were used in Estonian. The texts below are English translations.

A PDF version of these materials is available in [appendix.pdf](appendix.pdf).

---

## 1. Example Assignment

One programming assignment required students to process `isikud.txt`, an input file containing one person per line with tab-separated fields. The records included sex, age, salary, and other personal attributes. Students were instructed to preserve the source file's name and contents.

Students had to define `variant_0_1(f, f1)`, taking the source and output files as parameters. The function had to count men and women separately, calculate the mean salary for each group, and write the results as two specified Estonian-language sentences to `vastus.txt`. Mean values were to be rounded to the nearest integer.

A separate `peaprogramm()` function had to manage file opening and closing, call `variant_0_1(f, f1)`, reopen the results file for reading, and display its contents.

---

## 2. Written AI-Use Guidance for the Experimental Group

The guidance was provided in Moodle from week 1, specific to each assignment. The excerpts below are condensed translations of the guidance for the example assignment.

### Requesting AI assistance (RQ1)

**Plan before coding.** Ask AI to break the task into reading tab-separated fields, locating the sex and salary columns, counting records, calculating mean salaries, and writing results. Do not request the complete `variant_0_1` and `peaprogramm` solution.

**Request hints and explanations.** Ask for a small example of string splitting or numeric conversion rather than the whole solution. When debugging, provide the error and your code fragment. Example prompt:

> Explain why this error occurs and give me a hint about where to look, but do not write the complete correction.

### Evaluating AI-assisted code (RQ2)

**Check the specification.** Preserve the required function interfaces and filenames. Open `isikud.txt` for reading and `vastus.txt` for writing, check rounding and the specified Estonian output sentences, and manage opening, closing, and reopening files in `peaprogramm()`.

**Rework and explain code.** Write the main program logic independently and rework AI-provided fragments with attention to their meaning. Be able to explain each line; do not submit code whose logic cannot be explained.

**Verify independently.** Use a separate `test_isikud.txt` containing three or four records, both sexes, integer and decimal salaries, and rounding cases. Test the function with this file and compare its output with manual calculations. Preserve the original `isikud.txt`.

**Reflect on assistance.** Identify the stage at which AI helped and the part of the code written independently and tested.

A prompt log was recommended but not collected.

---

## 3. Student Questionnaire

The questionnaire was administered in Moodle in weeks 7 and 13, with identical wording for both groups. Items 1–10 were analyzed in the paper; responses to items 11–12 were not analyzed.

### Understanding programming

For statements 1–6, select one response. Refer to the topics already covered at the time of the survey.

Scale: 1 — Strongly disagree; 2 — Somewhat disagree; 3 — Unsure; 4 — Somewhat agree; 5 — Strongly agree.

1. I can explain in my own words how the program I submitted works.
2. I can write a small program on the topics covered from a blank starting point, without AI or a ready-made solution template.
3. I can independently find and correct a logical error in a small program.
4. I can independently modify my program when the instructor changes one of the task requirements.
5. I can select test data to check whether a program works correctly.
6. I can identify the concepts from the course materials used in my solution and explain how they are applied.

### AI use and learning experience

For questions 7–10, refer to your most recently submitted programming assignment.

**7. How many requests did you send to AI while completing that assignment?** Count each sent message as one request. An approximate number is acceptable.

- 0
- 1–2
- 3–5
- 6–10
- More than 10
- I do not remember

**8. What did you use AI for?** Select all that apply.

- Understanding the task requirements
- Developing a solution plan
- Obtaining the complete program code
- Writing part of the program
- Getting an explanation of code
- Finding or correcting an error
- Developing ways to test the program
- I did not use AI
- Other: ______

**9. At submission, did your program contain AI-generated sections that you could not explain?**

- No
- Yes
- I am unsure
- I did not use AI-generated code

**10. How did you check your program before submission?** Select all that apply.

- Ran it on the task's input data
- Compared some results with a manual calculation
- Checked it using additional examples
- Traced its execution step by step
- Asked AI to check the solution
- Did not check it
- Other: ______

**11. What helped you most to understand how your program works? Give a specific example.**

______

**12. Which part of the assignment was most difficult to complete independently?**

______
