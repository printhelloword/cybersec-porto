# SQL Queries for Security Investigation

## 1. Project Description

As part of its preventive security efforts, the cybersecurity department is investigating system logs to identify suspicious activities that could indicate potential security threats.

The system records every login attempt in a database. I was tasked with retrieving relevant data from the database to support further investigation and analysis.

## 2. SQL Queries and Explanations

### 2.1 Retrieve After-Hours Failed Login Attempts

```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00' AND success = 0;
```

The following capture shows records of failed login attempts that occurred outside business hours. The retrieved records contain details that may be useful for further investigation.

The query uses the `>` operator followed by the time value `'18:00'`, which represents the end of regular business hours. The `AND` operator is used with the condition `success = 0` to retrieve login attempts that meet both criteria: they occurred after business hours and were unsuccessful.

### 2.2 Retrieve Login Attempts on Specific Dates

```sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-09' OR login_date = '2022-05-08';
```

The team is also investigating suspicious events that occurred on May 8 and May 9, 2022. The following capture shows the login attempts recorded on those two dates.

The query uses the `WHERE` clause to specify two conditions based on the `login_date` field. These conditions are separated by the `OR` operator, allowing the database to retrieve records that match either date.

### 2.3 Retrieve Login Attempts Outside of Mexico

```sql
SELECT *
FROM log_in_attempts
WHERE country NOT LIKE 'MEX%';
```

The investigation also involves identifying login attempts that did not originate from Mexico, as shown in the following capture.

The `country` field contains entries such as `MEX` and `MEXICO`, both of which refer to the same country. By using the `NOT LIKE` operator with the pattern `'MEX%'`, the query excludes records where the country value starts with `MEX`, allowing the database to retrieve login attempts originating from other countries.

### 2.4 Retrieve Employees in the Marketing Department

```sql
SELECT *
FROM employees
WHERE department = 'Marketing'
  AND office LIKE 'East%';
```

This task involves retrieving employee records from the Marketing department whose office locations are in the East region.

The query uses the `WHERE` clause to specify the department condition, followed by the `AND` operator to add another condition for the office location. This ensures that the results include only employees who meet both criteria.

### 2.5 Retrieve Employees in Finance or Sales

```sql
SELECT *
FROM employees
WHERE department = 'Finance' OR department = 'Sales';
```

The following capture shows employee records belonging to either the Finance or Sales department.

The query uses the `OR` operator to separate the two department conditions. This allows the database to retrieve records that match either condition, including employees from both departments.

### 2.6 Retrieve Employees Not in the IT Department

```sql
SELECT *
FROM employees
WHERE department NOT LIKE 'Information Technology';
```

The team also needs to retrieve employee records for those who do not belong to the Information Technology department.

Since there are several departments other than Information Technology, specifying each department individually would be unnecessary. Instead, the query uses the `NOT` operator with the `LIKE` condition to exclude employees belonging to the Information Technology department.

For an exact comparison, the `<>` operator is more direct:

```sql
SELECT *
FROM employees
WHERE department <> 'Information Technology';
```

`<>` means "not equal to." The original `NOT LIKE` query also works for this exact value, but `<>` communicates the intended comparison more clearly.

## 3. Summary

I collected the necessary data to support the investigation activities. By utilizing SQL clauses and operators, I was able to filter and retrieve the relevant records based on the specified conditions.

Throughout this exercise, I applied multiple SQL operators, including `AND`, `OR`, `NOT LIKE`, and comparison operators, to handle different filtering requirements. This exercise helped me understand how SQL conditions can be combined to retrieve specific information from a database efficiently.

---

# English Learning Notes

These notes summarize the grammar, vocabulary, and technical-writing patterns covered while reviewing this portfolio.

## 1. Choosing the Right Tense

The tense depends on what the sentence is doing. A technical report does not need to use only one tense.

| Writing purpose | Common tense | Example |
|---|---|---|
| Describe how a system or query works | Simple Present | The `AND` operator combines two conditions. |
| Describe a completed task | Simple Past | I retrieved the necessary records. |
| Describe a project objective or assignment in the past | Simple Past | I was tasked with retrieving relevant data. |
| Describe progress up to the present | Present Perfect | I have collected the data required for the investigation. |

### Simple Past vs. Present Perfect

Both forms can be grammatically correct, but they present completed actions from different perspectives.

**Simple Past — reports a completed action**

> I collected the necessary data for the investigation.

Use this when documenting what you did as part of a completed activity. It is a natural choice for a portfolio that records completed tasks.

**Present Perfect — connects a past action to the present**

> I have collected the data required for the investigation.

This emphasizes that the data collection is complete and that the result is relevant now. It is common in progress updates or when explaining what has been accomplished up to the present.

A useful distinction:

- **Simple Past:** What did I do?
- **Present Perfect:** What have I accomplished up to now, and why is it relevant now?

A finished time expression such as `yesterday`, `last week`, or `on May 8` normally takes the Simple Past:

> I identified three suspicious login attempts yesterday.

Avoid:

> I have identified three suspicious login attempts yesterday.

## 2. Use Simple Present to Explain Technical Functionality

When explaining how SQL clauses, operators, commands, or tools work, Simple Present is generally the natural choice.

| Less natural in technical documentation | Preferred |
|---|---|
| The query is using the `WHERE` clause. | The query uses the `WHERE` clause. |
| The command is retrieving the records. | The command retrieves the records. |
| The operator is telling the database to filter the data. | The operator instructs the database to filter the data. |
| The condition is checking the department. | The condition checks the department. |

Why? These sentences describe general behavior or functionality, not an action happening only at the moment of writing.

## 3. Useful Grammar Patterns

### 3.1 Every + Singular Noun

Original:

> The system stores every login attempt details into the database.

Improved:

> The system records every login attempt in a database.

Rule: `Every` is followed by a singular countable noun.

Examples:

- Every login attempt is recorded.
- Every employee has an assigned department.
- Every file requires appropriate permissions.

To use the plural noun `details`, restructure the sentence:

> The database stores details of every login attempt.

### 3.2 By + Verb-ing (Explaining a Method)

Use `by + gerund` to explain how an action is performed or how a result is achieved.

Examples:

- By analyzing network traffic, I identified suspicious activities.
- By reviewing access logs, I identified unauthorized login attempts.
- By applying SQL conditions, I retrieved relevant records.

In the portfolio:

> By utilizing SQL clauses and operators, I was able to filter and retrieve the relevant records.

`Using` is also natural and often more concise than `utilizing`:

> By using SQL clauses and operators, I was able to filter and retrieve the relevant records.

### 3.3 Help + Someone + Base Verb

Use this pattern when describing what an exercise or activity helped you learn.

Structure:

`help + someone + base verb`

Examples:

- This exercise helped me understand SQL filtering.
- The investigation helped me identify suspicious activities.
- The project helped me recognize the importance of access control.

Do not write:

> This exercise helped me understanding SQL.

The verb after `helped me` is `understand`, not `understanding`.

### 3.4 Infinitive of Purpose: To + Base Verb

Use `to + base verb` to explain the purpose of an action.

Examples:

- I used SQL to retrieve relevant records.
- I reviewed the logs to identify suspicious activity.
- I updated the permissions to restrict unauthorized access.

When listing several purposes, keep the verb forms parallel:

> The commands were used to inspect permissions, modify access rights, and manage file ownership.

### 3.5 Active Voice vs. Passive Voice

**Active voice** focuses on who performs the action.

> I corrected the file permissions.

**Passive voice** focuses on the action or its recipient.

> The file permissions were corrected.

Passive voice is useful in technical reports when the outcome matters more than the person who performed the action.

Structure:

`Subject + was/were + past participle`

Examples:

- Unauthorized access was restricted.
- The configuration was updated.
- The suspicious records were identified.

## 4. Improve Technical Vocabulary

Use precise terms when explaining database operations and investigation activities.

| Original wording | More precise or natural wording |
|---|---|
| Fetch data | Retrieve data |
| Telling the system | Instructing the database |
| Data that fulfill conditions | Records that meet the conditions |
| Char | Character |
| Negate condition | Negation using the `NOT` operator |
| The query is using | The query uses |
| Desired data | Relevant records |
| Investigation activity | Investigation activities |

### SQL terminology: Clause, operator, operand, and condition

These terms are related but have different meanings.

| Term | Meaning | Example |
|---|---|---|
| Clause | A component of an SQL statement | `WHERE`, `FROM`, `SELECT` |
| Operator | Performs an operation or comparison | `AND`, `OR`, `NOT`, `>` |
| Operand | A value or expression an operator acts on | `login_time`, `'18:00'`, `success` |
| Condition | An expression evaluated as true or false | `success = 0` |

Example:

```sql
WHERE login_time > '18:00'
  AND success = 0;
```

- `WHERE` is a clause.
- `>` and `AND` are operators.
- `login_time`, `'18:00'`, `success`, and `0` are operands or values.
- `login_time > '18:00'` and `success = 0` are conditions.

Therefore, when describing the SQL techniques used in this exercise, say:

> I applied multiple SQL operators to handle different filtering requirements.

Rather than:

> I used multiple operands to filter the data.

## 5. Useful Sentence Patterns for Future Cybersecurity Reports

| Purpose | Sentence pattern |
|---|---|
| Introduce a project | In this project, I investigated... |
| Explain an objective | The objective of this task was to... |
| Describe completed work | I reviewed / analyzed / configured... |
| Explain a method | I used [tool or command] to... |
| Explain functionality | The query / command uses... |
| Describe findings | The analysis revealed that... |
| Describe results | As a result, ... was improved. |
| Explain learning | This exercise helped me understand... |
| Conclude a project | Overall, this exercise demonstrated... |

## 6. Summary vs. Conclusion

These sections are related, but they have slightly different purposes.

**Summary:** Recaps what you did and what happened.

> In this project, I examined login records, identified relevant entries, and retrieved data based on specific filtering conditions.

**Conclusion:** Explains what the results mean or what you learned.

> Overall, this exercise demonstrated how SQL operators and conditions can be used to filter database records and support security investigations.

For a short Coursera portfolio activity, these can be combined into one concise Summary section.

## 7. Key Takeaways

- Use **Simple Past** to document completed tasks: "I retrieved the records."
- Use **Present Perfect** to emphasize accomplishments up to the present: "I have retrieved the records."
- Use **Simple Present** to explain how technical components work: "The query filters the records."
- Use **by + verb-ing** to explain a method: "By reviewing the logs..."
- Use **help + someone + base verb**: "This exercise helped me understand..."
- Prefer precise technical terms such as `retrieve`, `operator`, `condition`, and `records`.
- Keep lists grammatically parallel: "to inspect, modify, and verify."

The goal is to explain technical work clearly and accurately, not to make every sentence sound complicated. Write your first draft independently, then review its grammar, clarity, and technical accuracy.
