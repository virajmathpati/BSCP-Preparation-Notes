# Web Cache Deception

What is Web Cache Deception?

Web cache deception is a vulnerability that enables an attacker to trick a web cache into storing sensitive, dynamic content.

![image.png](Web%20Cache%20Deception%204341-273e/image.png)

Web Caches

**a temporary storage system that saves copies of website files [Highlight end]** —like HTML pages, images, CSS, and JavaScript—so they can be delivered faster later without repeatedly fetching them from the original server.

![image.png](Web%20Cache%20Deception%204341-273e/image%201.png)

Cache Keys

**A unique identifier used to store, look up, and retrieve a specific piece of data from a cache**. 
E.g., URL path and query parameters, headers and content type.

Cache Rules

**Settings or policies - most commonly in CDNs and web platforms like Cloudflare - that control what content gets cached, how long it stays cached, and when requests skip the cache**.

- Static file extension rules - These rules match the file extension of the requested resource, for example `.css` for stylesheets or `.js` for JavaScript files.
- Static directory rules - These rules match all URL paths that start with a specific prefix. These are often used to target specific directories that contain only static resources, for example `/static` or `/assets`.
- File name rules - These rules match specific file names to target files that are universally required for web operations and change rarely, such as `robots.txt` and `favicon.ico`.

**The 4-Step Attack Flow**

1. **Identify a Dynamic Endpoint:** Find an endpoint returning sensitive data via `GET`, `HEAD`, or `OPTIONS`.
2. **Test Origin Mapping:** Append an arbitrary path to the URL (e.g., `/api/orders/123` → `/api/orders/123/foo`). If it still returns order data, the origin ignores the extra segment.
3. **Test Cache Rule:** Change the appended segment to a static extension (e.g., `/api/orders/123/foo.js`). If you get `X-Cache: hit` on the second request, the cache stores `.js` files.
4. **Weaponize:** Deliver the URL (`/api/orders/123/wcd.js`) to the victim. When they visit it, their private data is cached.

**Check the Headers:** Look for `X-Cache: hit/miss/dynamic/refresh` and `Cache-Control: public, max-age=...`.

| **Technique** | **How it Works** | **Example Payload** |
| --- | --- | --- |
| **1. Path Mapping** | Origin uses REST-style (ignores extra segments). Cache uses traditional mapping (looks at extension). | `/user/123/profile/wcd.css` (Origin serves profile, Cache stores as CSS) |
| **2. Delimiter Discrepancy** | Origin uses characters like `;` or `%23` (`#`) to stop parsing the path. The cache sees the full string. | `/profile;wcd.css` or `/profile%23wcd.css` |
| **3. Normalization Discrepancy** | Cache normalizes/decodes a path to match a static rule, while the origin resolves it to a dynamic endpoint. | `/aaa/..%2fresources/..%2fmy-account` |

Traditional URL mapping represents a direct path to a resource located on the file system

`http://example.com/path/in/filesystem/resource.html`

REST-style URLs abstract file paths into logical parts of the API

`http://example.com/path/resource/param1/param2`

Delimiter Discrepancies

- **The Flaw:** The Origin Server and the Cache treat specific characters differently.
- **The Goal:** Find a character the **Origin** treats as a "stop sign" (delimiter) but the **Cache** treats as a normal part of the path.
- **The Result:** You can append `.js` or `.css` to the URL to trick the cache into storing it, while the origin just serves the private page.

![image.png](Web%20Cache%20Deception%204341-273e/image%202.png)

**Exploiting static directory cache rules**

![image.png](Web%20Cache%20Deception%204341-273e/image%203.png)
