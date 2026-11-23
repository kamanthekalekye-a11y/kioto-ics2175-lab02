# ICS 2175 — INTRODUCTION TO COMPUTER PROGRAMMING

## LABORATORY 02 REPORT

### Selection and Decision-Making

**Student Name:** Kalekye Faith

**Registration Number:** ENB211/0020/2025

**Programme:** Agricultural and Biosystems Engineering

**Unit:** ICS 2175 — Introduction to Computer Programming

**Laboratory Number:** 02

**Date Performed:** 22 November 2026

**GitHub Username:** kamanthekalekye-a11y

**Pull Request Number:** #28\



## 2. Objective

The objective of this laboratory was to learn and apply selection and decision-making statements in the C programming language. The exercise aimed to develop skills in using relational and logical operators, if, if-else, else-if ladders, and switch statements to make decisions in a program.

The laboratory also aimed to enable me to classify students' marks into grades and determine pass or fail status, validate user input, and handle boundary cases correctly. Additionally, I intended to gain practical experience in compiling, testing, and running a C program using Code::Blocks, GCC, and the Windows terminal, as well as submitting my work through GitHub using a branch and pull request.


## 3. Environment and Setup

The laboratory was carried out using a Windows operating system. The C program was written and edited using Code::Blocks, while the GCC compiler was used to compile the source code.

The following tools and environment were used:

- **Operating System:** Microsoft Windows
- **IDE:** Code::Blocks
- **Compiler:** GCC (MinGW-w64)
- **GCC Version:** 14.2.0
- **Programming Language:** C
- **Terminal:** Windows PowerShell
- **Source File:** `improve.c`

The GCC compiler was located in the MinGW installation directory:

`C:\Program Files\CodeBlocks\MinGW\bin\gcc.exe`

The source file was stored in the laboratory project folder:

`C:\Users\Hp\OneDrive\Desktop\faith\kioto-ics2175-lab02\improve.c`

The program was compiled and executed through Windows PowerShell using GCC. This environment enabled me to test the program and verify its output for different mark values.


## 4. Exercise — Selection and Decision-Making

### 4.1 Description of the Program

The program was developed in C to accept a student's mark, validate the input, assign a grade, and determine whether the student has passed or failed.

The program uses selection and decision-making statements to execute different instructions depending on the value entered by the user.

### 4.2 Selection Statements Used

The following selection statements and operators were used in the program:

- **`if` statement:** Used to check whether the input is valid and whether the mark is within the acceptable range of 0 to 100.
- **`if-else` statement:** Used to determine whether the student has passed or failed.
- **`else-if` statement:** Used to assign a grade according to the mark entered.
- **`switch` statement:** Used to display a message corresponding to the grade assigned.
- **Relational operators:** Operators such as `>=`, `<`, and `>` were used to compare the mark against the grading limits.
- **Logical operators:** The `||` operator was used to check invalid marks, while the `&&` operator was used to check the pass condition.

### 4.3 Grade Classification

The program classifies marks using the following grading criteria:

| Mark range | Grade | Status |
|---|---|---|
| 80–100 | A | Pass |
| 70–79 | B | Pass |
| 60–69 | C | Pass |
| 50–59 | D | Pass |
| 0–49 | F | Fail |

Marks below 0 or above 100 are rejected as invalid.

### 4.4 Program Output

The program was executed using different input values to verify the grade classification and pass/fail decision.

Examples of observed results:

| Input mark | Grade | Status |
|---|---|---|
| 100 | A | Pass |
| 72 | B | Pass |
| 65 | C | Pass |
| 55 | D | Pass |
| 40 | F | Fail |
| 0 | F | Fail |

The program also displayed an invalid-input message when non-numeric input was entered and an invalid-mark message when a value outside the range 0 to 100 was entered.

### 4.5 Source Code

Insert the final contents of your `improve.c` file here. Ensure that the source code in the report is the same as the code submitted in your GitHub repository.


## 5. Testing and Troubleshooting

### 5.1 Testing the Program

The program was tested using different marks to confirm that the selection statements correctly classified grades and determined pass or fail status.

The following test cases were used:

| Test input | Expected result | Observed result |
|---|---|---|
| 0 | Grade F, Fail | Grade F, Fail |
| 40 | Grade F, Fail | Grade F, Fail |
| 50 | Grade D, Pass | Grade D, Pass |
| 72 | Grade B, Pass | Grade B, Pass |
| 79 | Grade B, Pass | Grade B, Pass |
| 80 | Grade A, Pass | Grade A, Pass |
| 85 | Grade A, Pass | Grade A, Pass |
| 100 | Grade A, Pass | Grade A, Pass |

The tests confirmed that the program correctly handled marks at important grading boundaries, including 50, 70, 80 and 100.

### 5.2 Input Validation

The program was also tested with invalid inputs to ensure that it did not accept incorrect marks.

- **Non-numeric input:** When text such as `hello` was entered, the program displayed an invalid-input message.
- **Negative mark:** When `-5` was entered, the program rejected the mark.
- **Mark above the maximum:** When `110` was entered, the program rejected the mark because it exceeded 100.

These tests demonstrated the use of input validation and decision-making statements to prevent invalid values from being processed.

### 5.3 Troubleshooting

During testing, different input values were used to check whether the program produced the correct results. The grading conditions and input validation were checked to ensure that marks were classified within the correct ranges.

The program was compiled using GCC and executed in Windows PowerShell. The successful execution of the program and the observed outputs confirmed that the program worked as expected for the tested cases.

### 5.4 Test Evidence

Screenshots were saved in the project’s `screenshots` folder to provide evidence of the program’s development and testing.

The screenshots include:

- Source code displayed in the editor.
- Program output for different marks.
- Tests for boundary values such as 0, 50, 79, 80 and 100.
- Git branch information.
- GitHub pull request evidence.

The screenshots provide visual proof that the program was implemented, compiled, tested and submitted through GitHub.


## 6. GitHub Workflow

### 6.1 Repository Setup

The laboratory assignment was completed using GitHub. The original repository was forked to my GitHub account so that I could work on my own copy of the project.

**Forked repository:**  
https://github.com/kamanthekalekle-a11y/kioto-ics2175-lab02

### 6.2 Branch Creation

A separate branch was created to complete the laboratory task without making changes directly to the main branch.

**Branch name:**
`student/ENB211-0020/2025/lab02`

The source code and other required files were added and updated on this branch.

### 6.3 Commits

The work was saved through multiple Git commits during the development process. The commits recorded changes to the source code, report and supporting files.

The changes were pushed to the forked repository on GitHub.

### 6.4 Pull Request

After completing the work, a pull request was created from my student branch to the original repository.

**Pull request number:** #28

**Pull request URL:**  
https://github.com/Kiotolabs/kioto-ics2175-lab02/pull/28

**Pull request title:**  
Lab 02 submission — ENB211/0020/2025

The pull request was submitted for review by the instructor. It was left open for review and was not merged by me.

### 6.5 GitHub Evidence

Screenshots were captured to show the GitHub workflow, including the branch and pull request.

These screenshots demonstrate that the laboratory work was uploaded to GitHub and submitted using the required pull request process.

## 7. Reflection

### 7.1 What I Learned

Through this laboratory exercise, I learned how to use selection and decision-making statements in the C programming language.

I gained practical experience using `if`, `if-else`, `else-if` and `switch` statements to control the flow of a program. I also learned how relational and logical operators can be used to compare values and make decisions.

The exercise improved my understanding of input validation, grade classification and testing programs using different values.

### 7.2 Challenges Encountered

One of the challenges was ensuring that the grading conditions were arranged correctly so that each mark received the appropriate grade.

Another challenge was testing the program with different input values, including invalid marks and non-numeric input, to confirm that the program behaved correctly.

### 7.3 How I Addressed the Challenges

I addressed these challenges by compiling and running the program using GCC and Windows PowerShell. I tested different marks and compared the output with the expected results.

I also used screenshots to record the program's output and provide evidence of successful testing.

### 7.4 What I Would Do Differently

In future programming exercises, I would plan the program's logic more carefully before writing the code. I would also test boundary values early in the development process and organize my source code and report files more systematically.

This exercise helped me develop confidence in writing, compiling, testing and submitting C programs.

## 8. Conclusion

The laboratory exercise on selection and decision-making was successfully completed. The objective of learning and applying selection statements in C was achieved through the development and testing of a program that classifies marks into grades and determines pass or fail status.

The program used `if`, `if-else`, `else-if` and `switch` statements, together with relational and logical operators, to make decisions based on user input.

Testing with different marks confirmed that the program produced the expected results for the tested cases. Input validation was also included to reject non-numeric input and marks outside the acceptable range.

The laboratory work was compiled and tested using GCC and Windows PowerShell. The source code, report and supporting screenshots were prepared and submitted through GitHub using a separate branch and pull request.

Overall, the exercise improved my understanding of selection statements, input validation, program testing and the use of GitHub for submitting programming assignments.

## 9. Evidence

This section contains screenshots captured during the development, testing and submission of Laboratory 02. The screenshots provide evidence of the source code, program outputs, test cases, Git branch and pull request.

### 9.1 Source Code Evidence

The following screenshots show the source code of the C program:

1. `improve.c-01.png`
2. `improve.c-02.png`
3. `improve.c-03.png`
4. `improve.c-04.png`
5. `source code-main.c.png`
6. `source code-main.c 02.png`

### 9.2 Program Output Evidence

The following screenshots show the program output for different marks:

1. `improve-output-01.png`
2. `improve-output02.png`
3. `input-0output.png`
4. `input-40output.png`
5. `input-50output.png`
6. `input-72output.png`
7. `input-79output.png`
8. `input-80output.png`
9. `input-85output.png`
10. `input-100output.png`

These screenshots demonstrate the program's grade classification and pass/fail decisions for different input values.

### 9.3 GitHub Evidence

The following screenshots provide evidence of the GitHub submission process:

1. `branch.png` — shows the student branch.
2. `pull-request.png` — shows the pull request submitted for review.

### 9.4 Summary of Evidence

The screenshots collectively demonstrate the development of the program, the source code, testing with different marks, and submission through GitHub.

All evidence files are stored in the project's `screenshots` folder.