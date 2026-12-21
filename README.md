cd C:\Users\Administrator\desktop
@'
# hw04-grade

Grade calculator in Node.js using `if / else if / else`, a ternary operator for pass status, and a `switch` statement for messages.

## Terminal Output

~~~text
PS C:\Users\Administrator\desktop> node grade.js
Score: 87 | Grade: B | Status: passed | Great job.

Score: 0 | Grade: F | Status: not passed | Needs another attempt.
Score: 50 | Grade: F | Status: not passed | Needs another attempt.
Score: 51 | Grade: E | Status: passed | Barely passed.
Score: 91 | Grade: A | Status: passed | Excellent work.
Score: 100 | Grade: A | Status: passed | Excellent work.
~~~

## Boundary Tests

| Score | Expected Grade | Program Output |
| --- | --- | --- |
| 0 | F | Score: 0 \| Grade: F \| Status: not passed \| Needs another attempt. |
| 50 | F | Score: 50 \| Grade: F \| Status: not passed \| Needs another attempt. |
| 51 | E | Score: 51 \| Grade: E \| Status: passed \| Barely passed. |
| 91 | A | Score: 91 \| Grade: A \| Status: passed \| Excellent work. |
| 100 | A | Score: 100 \| Grade: A \| Status: passed \| Excellent work. |
'@ | Set-Content -Path .\README.md -Encoding utf8
