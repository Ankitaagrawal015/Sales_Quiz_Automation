
# Basics of Sales Quiz Automation

## 1. Project Overview
This project is an automated online quiz designed to assess participants' knowledge of basic sales concepts.

The quiz contains 15 multiple-choice questions, with 30 seconds allowed for each question.

## 2. Technologies Used
- Baserow – Database management
- n8n – Workflow automation
- HTML, CSS and JavaScript – Quiz interface
- Webhook – Communication between the quiz and n8n

## 3. Project Features
- Participant name and email collection
- 15 multiple-choice questions
- Four options per question
- 30-second countdown for each question
- Automatic movement to the next question when time expires
- Automatic answer submission
- Automatic score calculation
- Participant response storage in Baserow

## 4. Database Structure

### Table 1: Sales_Questions
Stores:
- Question ID
- Questions
- Options A, B, C and D
- Correct answer
- Time limit
- Marks

### Table 2: Quiz_Responses
Stores:
- Participant name
- Email
- Answers to all 15 questions
- Total score
- Submission date
- Result status

## 5. Workflow
1. Participant opens the quiz page.
2. Participant enters their name and email.
3. The quiz displays questions with a countdown timer.
4. Answers are collected.
5. The quiz sends the answers to the n8n webhook.
6. n8n retrieves the correct answers from Baserow.
7. The Code node calculates the participant's score.
8. Baserow stores the participant's responses and score.

## 6. Project Files
- sales_quiz.html – Participant-facing quiz page
- README.md – Project documentation

## 7. Testing
The workflow was tested successfully using a demo participant.

Test participant: Demo Participant
Test email: demo@example.com

The submission was successfully recorded in the Quiz_Responses table.

## 8. Important Notes
- The quiz page currently runs locally.
- The n8n workflow must remain published for production webhook submissions.
- The webhook currently has no authentication.
- The countdown timer runs in the participant's browser.
