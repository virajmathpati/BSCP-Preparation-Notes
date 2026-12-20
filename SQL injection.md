# SQL injection - Pending

What is SQL injection?

- allows an attacker to modify/interfere with queries that the application makes to its database.

impact

- Passwords.
- Credit card details.
- Personal user information.
- sensitive information disclosure

```jsx
— Recon —
[ ] Identify all user-controlled inputs that may reach a database query
[ ] Test URL/query parameters, POST body parameters, cookies, headers, and JSON/XML inputs
[ ] Identify whether the input is string-based, numeric, or another SQL context
[ ] Check whether modifying the input changes the response, error, or application behavior
[ ] Test special characters such as ', ", ), ;, and --
[ ] Look for SQL/database error messages
[ ] Compare normal vs modified responses for behavioral differences
[ ] Determine the database type if possible from errors, syntax, or behavior  

— Variants to Try —
[ ] Classic SQLi → modify query logic using boolean conditions
[ ] String-based SQLi → test quote termination such as '
[ ] Numeric SQLi → test arithmetic/boolean manipulation without quotes
[ ] UNION SQLi → determine column count → identify compatible columns → retrieve data
[ ] Error-based SQLi → trigger database errors and inspect information disclosed
[ ] Boolean-based Blind SQLi → compare TRUE vs FALSE responses
[ ] Time-based Blind SQLi → use conditional database delays
[ ] Out-of-band SQLi → test external interaction when direct response is unavailable
[ ] Second-order SQLi → input is stored first and becomes dangerous when later used in a query
[ ] Filter/WAF bypass → encoding, case variation, comments, alternative syntax  

— Exploitation Flow —
[ ] Confirm that the input is actually SQL-injectable
[ ] Determine the SQL context
[ ] Identify the database type if required
[ ] Determine the number of columns for UNION-based SQLi
[ ] Find which columns can contain useful data
[ ] Identify the database/schema/tables/columns when necessary
[ ] Extract only the data required to demonstrate impact
[ ] If authentication/authorization can be bypassed, verify the resulting privilege level
[ ] Document the original request, payload, response, and security impact  

— Blind SQLi Flow —
[ ] Establish a reliable TRUE/FALSE difference
[ ] Test a known condition
[ ] Test the inverse condition
[ ] If responses are indistinguishable, test time-based behavior
[ ] Identify database structure using conditional queries
[ ] Extract values character-by-character only when necessary  

— Gotchas —
[ ] A database error alone is not sufficient — confirm controllable query behavior
[ ] Don't assume every parameter is string-based — determine the actual SQL context
[ ] -- comment syntax may require a trailing space depending on the database
[ ] UNION queries generally require compatible column count and data types
[ ] Boolean blind SQLi requires a reliable observable difference between TRUE and FALSE
[ ] Time-based SQLi requires a measurable delay; network latency can create false positives
[ ] A WAF blocking an obvious payload does not prove the parameter is not vulnerable
[ ] Don't stop after finding SQLi — determine whether it enables authentication bypass, data access, modification, or other meaningful impact
[ ] Second-order SQLi: the injection may occur in a completely different request from where the malicious input was originally submitted
```

**How to prevent SQL injection**

- Most SQL injection vulnerabilities can be prevented by using **parameterized queries**.
- Parameterized queries are also called **prepared statements**.
- User input is supplied as a parameter rather than becoming part of the SQL query structure.
- This prevents user input from interfering with the intended SQL syntax.

**SQL injection in different parts of the query**

- Most SQL injection occurs within the `WHERE` clause of a `SELECT` query.
- SQL injection can occur **at any location within the query** and across different SQL query types.

**Retrieving hidden data**

```jsx
https://insecure-website.com/products?category=Gifts
```

Application constructs:

```jsx
SELECT * FROM products WHERE category = 'Gifts' AND released = 1

Query meaning:
- * → all details
- products → table
- category = 'Gifts' → only products in the Gifts category
- released = 1 → hide unreleased products
- Unreleased products can be assumed to have released = 0.

Application has no SQL injection defenses.
Attacker-controlled input can modify the SQL query.
```

### **SQL injection UNION attacks**

A `UNION` attack lets you append another `SELECT` query to retrieve data from other database tables when query results are reflected in the response.

Pre-req:

- **Same number of columns**
    - The original query and injected `SELECT` must return the same number of columns.
- **Compatible data types**
    - Data types in corresponding columns must be compatible.

**Determining the number of columns required**

1. Increment the column index in `ORDER BY` until the response changes or an error occurs to determine the original query's column count.
    - `ORDER BY` can reference columns by **index**, so column names are not required.
    - Increment the index:
        - `1`
        - `2`
        - `3`
        - etc.
    - When the index exceeds the actual number of columns, the database produces an error or the application response changes.
2. Increment the number of `NULL` values in a `UNION SELECT` until the number matches the original query's column count.
    - Submit `UNION SELECT` with increasing numbers of `NULL` values.
    - If the number of `NULL`s does not match the original column count → error/response difference.
    - When the number matches:
        - The database returns an additional row containing `NULL` values.
        - The HTTP response may show additional content or another detectable difference.

**Finding columns with a useful data type**

1. After finding the column count, test each column with a string value to identify which columns can display/extract string data.
    - Interesting data is normally in **string form**.
    - A `UNION SELECT` can retrieve it only through a column whose data type is compatible with strings.
    - After determining the number of columns:
        - Place a string value in each column one at a time.
        - Keep the remaining columns as `NULL`.
    - If the string is incompatible with the column's data type → database error.
    - If no error occurs and the response contains the injected string → that column is suitable for string data.
    

**Retrieving multiple values within a single column**

1. When only one column is available, concatenate multiple values into that column using a separator.
    - Some queries return only **one column**.
    - Multiple values can still be retrieved by concatenating them together.
    - A separator helps distinguish the individual values.
    - On **Oracle**, `||` is the string concatenation operator.

**Querying the database type and version**

1. Use database-specific SQL queries through SQL injection to identify the database technology and version.
    - Different database systems support different version-identification queries.
    - Inject provider-specific queries and observe the application's response.
    - A successful query may reveal:
        - Database type.
        - Database version.
        - Additional build or environment details.

**Listing the contents of the database**

**`INFORMATION_SCHEMA`** is a standardized schema in relational database management systems (RDBMS) that provides metadata about the database system

1. Query the `information_schema` views to discover database tables, column names, and their data types.
    - Most database types, except Oracle, provide information through `information_schema` views.
    - `information_schema.tables` → lists database tables.
    - `information_schema.columns` → lists table columns and their data types.
    - This helps identify the database structure before retrieving relevant data.

### **Blind SQL injection**

Blind SQL injection occurs when an application is vulnerable to SQL injection, but its HTTP responses do not contain the results of the relevant SQL query or the details of any database errors.

**Exploiting blind SQL injection by triggering conditional responses**

1. Extract data from a database by injecting Boolean conditions and observing differences in application responses.
    - The application does not directly display database query results.
    - Instead, the response changes depending on whether the injected SQL condition is true or false.
    - Example response indicator: `"Welcome back"` message.
        - True condition: Query returns results; message appears.
        - False condition: Query returns no results; message does not appear.
    - This allows data extraction one character at a time.

### **Error-based SQL injection**

1. Use database errors and differences in HTTP responses to infer conditions or extract sensitive data when query results are not directly visible.
    - Error-based SQL injection uses database error messages to extract or infer sensitive information.
    - Can be useful in blind SQL injection when normal query results are not visible.
    - Two main techniques:
        - Conditional errors: Trigger an error only when a Boolean condition is true.
        - Verbose SQL errors: Cause error messages to reveal data returned by a query.
    - Success depends on database configuration and the types of errors that can be triggered.

### **Exploiting blind SQL injection using out-of-band (OAST) techniques**

1. When normal blind-SQLi techniques provide no observable response difference, trigger an out-of-band network interaction to a system you control and use that interaction to infer or exfiltrate data.
    - The application may execute the vulnerable SQL query **asynchronously** in another thread.
    - The original HTTP response does not depend on:
        - Whether the query returns data.
        - Whether a database error occurs.
        - How long the query takes.
    - Therefore, these blind SQLi techniques may not work:
        - Conditional responses.
        - Conditional errors.
        - Time delays.
    - Instead, the injected SQL can trigger a **network interaction** with a system controlled by the tester.
    - The interaction itself becomes the signal that the SQL injection was successfully executed.

1. **SQL injection with filter bypass via XML encoding**
    1. SQL injection can occur in any user-controlled input that reaches a SQL query, including JSON and XML, and encoding can sometimes bypass weak keyword-based filters.
        - SQL injection is **not limited to query-string parameters**.
        - Any controllable input processed as part of a SQL query can potentially be injectable.
        - Examples of input formats:
            - Query strings
            - JSON
            - XML
        - Different input formats can provide opportunities to **obfuscate SQL injection payloads**.
        - Weak WAF/filter implementations may simply search for common SQL keywords.

1. **Blind SQL injection with out-of-band data exfiltration**
    1. After confirming an out-of-band interaction, the same channel can be used to directly exfiltrate database data, making OAST a powerful blind SQLi technique.
        - First confirm that SQL injection can trigger an **out-of-band interaction**.
        - The out-of-band channel can then be used not only for detection, but also for **data exfiltration**.
        - In the example:
            - The `Administrator` password is retrieved.
            - The password is stored in `@p`.
            - `@p` is appended to a unique Burp Collaborator subdomain.
            - `xp_dirtree` triggers a DNS lookup.
            - The captured DNS interaction reveals the password

### Second Order SQL injection

1. Second-order SQL injection occurs when malicious input is safely stored first, but later retrieved and unsafely inserted into another SQL query.
    
    ```jsx
    HTTP request
        ↓
    User input
        ↓
    Stored safely in database
        ↓
    Later HTTP request
        ↓
    Stored input retrieved
        ↓
    Unsafely incorporated into SQL query
        ↓
    SQL injection
    ```
    
    - The malicious input is **stored first**.
    - No SQL injection occurs when the data is initially stored.
    - A later request retrieves the stored value.
    - The application then uses that value unsafely in a SQL query.
    - This is also called **stored SQL injection**.
