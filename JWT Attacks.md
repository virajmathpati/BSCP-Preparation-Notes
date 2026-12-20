# JWT Attacks

**What are JWTs?**

A standardized format for sending cryptographically signed JSON data between systems and most commonly used to send information ("claims") about users as part of authentication, session handling, and access control mechanisms.

**JWT format : a header, a payload, and a signature**

![image.png](JWT%20Attacks/image.png)

1. The header contains metadata about the token itself, while the payload contains the actual "claims" about the user.

**JWT signature**

- The server that issues the token typically generates the signature by hashing the header and payload
- In some cases, they also encrypt the resulting hash; this process involves a secret signing key.

> Understanding `jku` and JWK Sets
> 
- `jku` (JWK Set URL) is a JWT header parameter that specifies a URL where the server can fetch a JWK Set containing public keys for signature verification.
- A JWK Set is a JSON object containing a `keys` array, with each entry representing a public key.
- Some applications expose their legitimate keys at endpoints such as `/.well-known/jwks.json`.

> Understanding the `kid` parameter
> 
- `kid` (Key ID) identifies which cryptographic key the server should use to verify a JWT's signature.
- The server may use the `kid` to look up a key in a JWK Set, database, or filesystem.
- The JWS specification does not define a fixed format for `kid`; developers can use arbitrary strings, including filenames.

Vulnerability: If the server uses `kid` in a filesystem path without proper validation, an attacker may use directory traversal to make the server read an arbitrary file as the verification key.

> **Exploiting flawed JWT signature verification**
> 
1. **Accepting arbitrary signatures**
    1. Modify JWT claims - JWTs are self-contained, so the server must verify the signature to ensure claims haven't been altered. If signature verification is flawed, modify claims such as `username` or `isAdmin`.
    2. Exploit - Decode the JWT, change `username` to another user to impersonate them, or set `isAdmin: true` to attempt privilege escalation. Send the modified token and check whether the server accepts it.
2. **Accepting tokens with no signature**
    1. The JWT header's `alg` parameter specifies the signing algorithm. Setting it to `none` removes the signature, potentially allowing token modification if the server accepts unsigned JWTs.
    2. Decode the JWT, modify the claims (e.g., `isAdmin: true`), set `alg` to `none`, remove the signature, and retain the trailing dot after the payload. Test variations in capitalization or encoding if the server filters `none` incorrectly.
3. **Brute-forcing secret keys using hashcat**
    1. HS256 uses a shared secret key to sign and verify JWTs. If the secret is weak, default, or hardcoded, an attacker can recover it using a wordlist and generate valid signatures for modified tokens.
    2. Given a valid signed JWT and a secret wordlist, run:
        
        ```jsx
        hashcat -a 0 -m 16500 <jwt> <wordlist>
        ```
        
    3. Modify JWT claims (e.g., `username` or `isAdmin`) and re-sign the token using the recovered secret. Submit it and verify whether the server accepts the modified claims.
4. **Injecting self-signed JWTs via the jwk parameter**
    1. Log in to your own account and send the post-login `GET /my-account` request to Burp Repeater.
    2. Change the request path to `/admin` and send it. Observe that the admin panel is restricted to the `administrator` user.
    3. Generate RSA key pair
        - Open Burp Suite's JWT Editor Keys tab.
        - Click New RSA Key → Generate → OK.
        - Burp generates and stores a new RSA public-private key pair. The private key signs the modified JWT, while the public key is embedded in the token for verification.
    4. Modify and sign the JWT
        - Return to the `GET /admin` request in Repeater and open the extension's JSON Web Token tab.
        - Change the `sub` claim from your username to `administrator`:
            
            ```jsx
            {
              "sub": "administrator"
            }
            ```
            
        - The `sub` (subject) claim identifies the user represented by the token.
        - Click Attack → Embedded JWK, select your generated RSA key, and click OK.
        - Burp signs the modified token with your private key and adds the matching public key to the JWT
    5. Access the admin panel
        - Send the modified `GET /admin` request.
        - If the server trusts the embedded public key, it accepts the forged signature and treats you as the administrator.
        - The admin panel response contains the user deletion endpoint:
            
            ```jsx
            GET /admin/delete?username=carlos
            ```
            
        - Send the request to this endpoint to delete `carlos` and complete the lab.
5. **Injecting self-signed JWTs via the jku parameter**
    - Normally, the server should fetch verification keys only from trusted sources.
    - If the server blindly trusts the attacker-controlled `jku` URL, an attacker may host their own JWK Set containing a public key they control.
    
    The attack concept is:
    
    - Attacker generates an RSA key pair and hosts the public key in a JWK Set.
    - The JWT header references that JWK Set through `jku` and identifies the key using `kid`.
    - The attacker modifies the JWT claims and signs the token with their private key.
    - If the server fetches and trusts the attacker's public key, it may accept the forged signature and modified claims.
    
    URL allowlist bypass
    
    - Some applications restrict `jku` to trusted domains.
    - Incorrect URL parsing or weak allowlist validation may allow an attacker to bypass these restrictions.
    - This is related to SSRF allowlist bypass techniques, where the application incorrectly validates the destination URL.
6. **Injecting self-signed JWTs via the kid parameter**
    
    If the application accepts a traversal path resolving to `/dev/null` as the verification key, the resulting secret is an empty string.
    
    For an HS256 JWT, an attacker can then:
    
    - Set the `kid` to a path that resolves to `/dev/null`.
    - Modify the JWT payload, such as changing `sub` to `administrator`.
    - Sign the modified token using an empty HMAC secret.
    - Send the token and check whether the server accepts it.
    
    Key point: A path traversal in `kid`, combined with symmetric signature verification and a predictable file, can allow an attacker to forge valid JWTs.
