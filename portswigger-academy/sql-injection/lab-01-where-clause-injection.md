# SQL Injection Vulnerability in WHERE Clause Allowing Retrieval of Hidden Data

**Platform:** PortSwigger Academy
**Link:** https://portswigger.net/web-security/sql-injection (Apprentice lab)
**Date:** 2026-08-16
**Difficulty:** Easy (Apprentice)

## Objective

Perform a SQL injection attack on the product category filter to make the application display unreleased products that should normally be hidden.

## Vulnerability Type

SQL Injection — Boolean-based, via unsanitized user input in a WHERE clause.

## Approach

- Selected a product category on the site and observed that the choice was passed directly into the URL as a `category` parameter.
- Recognized that this parameter gets inserted into a backend SQL query without proper sanitization: `SELECT * FROM products WHERE category = 'x' AND released = 1`
- Modified the `category` parameter in the URL to close the existing string and inject a condition that is always true, while commenting out the rest of the original query.
- Reloaded the page with the modified URL and confirmed that all products — including unreleased ones — were now displayed.

## Tools Used

- Browser address bar only (no proxy tool needed for this lab)

## Root Cause

The application concatenates user-supplied input directly into a SQL query string instead of using parameterized queries. This allows an attacker to alter the logical structure of the query itself, not just the value being searched for.

## Remediation

Use parameterized queries (prepared statements) so user input is always treated as data, never as executable SQL. Additionally, apply input validation/allow-listing on the category parameter, and enforce least-privilege database permissions so even a successful injection has limited impact.

## What I Learned

Even a simple, single-parameter filter can become a full data-exposure vulnerability if input isn't separated from query logic. This reinforced why WebGuard's scanning logic needs to specifically test for unsanitized input reflected into backend queries, not just look for obvious error messages.

---
