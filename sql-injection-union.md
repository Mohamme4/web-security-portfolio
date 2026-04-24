# SQL Injection - UNION Attack (Data Extraction)

## What I tested
I tested a product parameter that seemed to interact with the database. I wanted to check if it was vulnerable to SQL injection.

## How I found it
I tried adding a single quote (') in the URL, and the page behavior changed. This made me think there might be a SQL injection vulnerability.

## Exploitation steps
1. Started with a basic test using '
2. Used 'ORDER BY to find the number of columns
3. After that, I used UNION SELECT to try extracting data
4. I was able to get usernames and passwords from another table

## Payload example
' UNION SELECT username, password FROM users--

## Impact
An attacker could access sensitive data like usernames and passwords, which could lead to account takeover.

## Fix
Use prepared statements and avoid building SQL queries directly from user input.
## Notes
At first, I wasn’t sure if it was vulnerable, but after testing, it worked.
