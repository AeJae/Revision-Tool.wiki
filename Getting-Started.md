## Creating a Question Bank File

1. Install the application. [(?)](https://github.com/AeJae/Revision-Questions/wiki#installation-instructions)
2. Create a .txt file in the top level directory (same place as the README).
3. Use the following examples to create questions.

## Question Examples
**There are three types of question:**
1. True or False
2. Multiple Choice
3. Text Input/Fill in the Blank
### Understanding the Symbols
- `&` is used to separate questions.
- `$` is used to separate sections within a question.
- `[]` is used to denote a list.
- `;` is used to separate items in a list.
### More Info
Aside from the question type (TF, Multi, Text), there is no requirement on use of upper or lower case.
### True or False
`TF$<Source>$<Question>$<Correct Option>&`
```plaintext
TF$Lecture 7 Part 1$This is a repository.$True&
```