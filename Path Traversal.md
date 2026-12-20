# Path Traversal

What is Path Traversal?

A vulnerability that allows an attacker to read (and sometimes write) arbitrary files on the server running the application.

**Why it happens:** The application takes user input (like a filename) and uses it to access files without properly validating that the user is staying inside the intended directory.

- **What it is:** A vulnerability that allows an attacker to read (and sometimes write) arbitrary files on the server. Also known as Directory Traversal.
- **How it works:** Applications often append user input to a base directory to fetch a file (e.g., `/var/www/images/` + `filename=218.png`).
- **The Flaw:** By injecting `../` sequences, you step backwards out of the intended directory.
    - *Example:* `/var/www/images/` + `../../../etc/passwd` → Resolves to `/etc/passwd`.
- **Windows:** Use `..\..\..\windows\win.ini` (Windows accepts both `../` and `..\`).
- **Impact:** Read source code, steal backend credentials, read OS files, or write to files for RCE.

### **Prevention (For your report)**

The ultimate fix is to **not pass user input to filesystem APIs**. If you must, use a two-layer defense:

1. **Allowlist:** Only permit alphanumeric characters.
2. **Canonicalization:** Use a filesystem API to resolve the absolute path, then verify the resolved path starts with the expected base directory.
    
    *(Java Example: `file.getCanonicalPath().startsWith(BASE_DIRECTORY)`)*
