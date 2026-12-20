# Access Control

> **What is access control?**
> 

Access control is the application of constraints on who or what is authorized to perform actions or access resources

- **Authentication** - confirms that the user is who they say they are.
- **Session management -** identifies which subsequent HTTP requests are being made by that same user.
- **Access control -** determines whether the user is allowed to carry out the action that they are attempting to perform.

```jsx
1. Vertical access controls
2. Horizontal access controls
3. Context-dependent access controls - Ex) a retail website might prevent users from modifying the contents of their shopping cart after they have made payment.
```

### **Examples of broken access controls**

> Vertical privilege escalation
> 
1. Unprotected functionality
    1. Look for admin URLs through links, `robots.txt`, JS files, or endpoint enumeration.
    2. Access directly as a low-privileged user - If the server doesn't enforce authorization, the user can access the privileged functionality
2. Unprotected admin functionality with unpredictable URL
    1. Look for hidden privileged URLs - Check JavaScript, page source, or client-side code for admin functionality URLs.
    2. Access the hidden URL as a low-privileged user - If the server doesn't enforce authorization, the hidden functionality can be accessed.
3. Parameter-based access control
    1. Identify client-controlled role/access parameters - Check hidden fields, cookies, or query parameters such as `admin=true` or `role=1`.
    2. Modify the value - Change the parameter to a privileged value and check whether unauthorized functionality becomes accessible.
4. Broken access control - Platform misconfiguration
    1. URL-based access control
        - Some applications enforce authorization at the platform/front-end layer based on the requested **URL and HTTP method**.
        - Example: `DENY: POST /admin/deleteUser`
    2. HTTP header-based URL override
        - Some frameworks support headers such as:
            
            `X-Original-URL: /admin/deleteUser
            X-Rewrite-URL: /admin/deleteUser`
            
        - If the front-end restricts `/admin/deleteUser` but the backend honors these headers, an attacker may access the restricted endpoint by sending:
            
            ```
            POST /
            X-Original-URL: /admin/deleteUser
            ```
            
5. Broken access control resulting from URL-matching discrepancies
    1. The access-control layer and application may interpret URL paths differently. Try variations such as:
        
        `/admin/deleteUser
         /ADMIN/DELETEUSER
         /admin/deleteUser/
         /admin/deleteUser.anything`
        

> **Horizontal privilege escalation**
> 
1. User ID controlled by request parameter
    - Modify user-controlled identifiers - Change parameters such as `id`, `userId`, or account IDs to access another user's resources.
        
        ```
        GET /myaccount?id=124
        ```
        
        If your own ID is `123`, try another user's ID.
        
    - Verify unauthorized access - Check whether you can access another user's data or perform actions on their behalf without authorization.
2. User ID controlled by request parameter, with unpredictable user IDs
    1. User IDs may be unpredictable GUIDs rather than sequential numbers, making them difficult to guess. However, other users' GUIDs may be exposed in messages, reviews, or other application features.
3. User ID controlled by request parameter with data leakage in redirect
    1. Redirect-based access control - The application redirects unauthorized users to the login page but may still include the targeted user's sensitive data in the response body.

> **Horizontal to vertical privilege escalation**
> 
1. User ID controlled by request parameter with password disclosure
    1. Exploit horizontal access control flaws by changing user IDs to access an administrator's account page or data.
    2. If the admin page exposes credentials, password-reset functionality, or privileged features, compromise the administrator account to gain higher-level access.
2. Access control vulnerabilities in multi-step processes
    1. Missing authorization on later steps - Applications may enforce access control on initial steps but omit checks on the final confirmation or execution step.
    2. Exploit - Capture the final-step request in Burp Suite and submit it directly, bypassing earlier steps, with the required parameters. Verify whether the unauthorized action succeeds.
3. Referer-based access control
    1. Referer validation bypass - The application checks whether the `Referer` header contains the admin page URL instead of enforcing authorization on sensitive endpoints.
    2. Exploit - Directly request the restricted endpoint (e.g., `/admin/deleteUser`) and set `Referer: https://target.com/admin` in Burp Repeater. Verify whether the action succeeds without admin privileges.
    
    > Key point: The `Referer` header is attacker-controllable and must not be trusted for authorization.
    >
