# Security Learning Log

## 2026-12-19 (Day 1)
- Topic: Access control
- Lab: Unprotected admin functionality
- What I did: found the admin panel path in robots.txt, opened it directly, deleted user carlos
- Learned: hiding a URL is not security. The server must check who the user is. This is vertical privilege escalation (normal user reaching admin functions).
- Commands learned: cd, ls, pwd, git add/commit/push
- Next: Lab 2, unprotected admin functionality with unpredictable URL


## 2026-12-20 (Day 2)
- Lab: Unprotected admin functionality with unpredictable URL
- Learned: the admin URL was leaked in the page source, so a random URL is not protection
- Type: vertical privilege escalation
- Real-world use: search page source and JavaScript files for hidden endpoints


## 2026-12-21 (Day 3)
- Lab: User role controlled by request parameter
- Learned: the Admin cookie was trusted by the server and editable by the client (Admin=false to Admin=true). Changing cookies/headers/params is always possible on the client, so the server must check role from its own session, never from client-supplied data.
- Type: vertical privilege escalation (parameter-based control)
- Tool: Burp Repeater, edited cookie directly, changed path to /admin then /admin/delete?username=carlos

## 2026-12-21 (Day 3, continued)
- Lab: User role can be modified in user profile
- Learned: the account update response included a hidden "roleid" field (0 = user). Sent POST with roleid=2 in Burp Repeater to become admin. This is mass assignment, the server blindly accepted a field it should never let the client set.
- Type: vertical privilege escalation
- Spring Boot note: this is why you use a DTO to control which fields can be set from a request, never bind a request body straight to the User entity


## 2026-12-22 (Day 4)
- Lab: User role controlled by request parameter — Admin cookie trusted by server, changed false to true in Repeater
- Lab: User role can be modified in user profile — hidden roleid field in response, sent roleid=2 via POST (mass assignment)
- Lab: URL-based access control can be circumvented — front-end blocked /admin, but back-end trusted X-Original-URL header to bypass it
- Takeaway: client-controlled values (cookies, hidden fields, headers) must never be trusted for access decisions. Server must check role/identity from its own session every time.
- 3 labs done, 3-day streak


## 2026-12-22 (Day 4, continued)
- Lab: User ID controlled by request parameter
- Learned: the server used the `id` parameter from the URL to decide whose account data to return, without checking it matched the logged-in user. Changed id=wiener to id=carlos in Repeater and read his API key directly.
- Type: horizontal access control (IDOR)
- Takeaway: vertical = going UP to a more powerful role (user to admin). Horizontal = staying at the SAME level but reaching another user's data. Both happen when the server trusts client input instead of checking identity/role itself.


## 2026-12-22 (Day 4, continued)
- Lab: User ID controlled by request parameter, with unpredictable user IDs
- Learned: the id parameter was a UUID, not guessable directly, but Carlos's ID was leaked through a blog comment (clicking his name/avatar revealed his real id in the link). Used that id in /my-account?id=... to read his API key.
- Type: horizontal access control (IDOR)
- Takeaway: "random" IDs aren't real protection if the ID gets exposed anywhere else on the site, comments, avatars, author links, API responses. Always check where else a user's identifier might leak.
