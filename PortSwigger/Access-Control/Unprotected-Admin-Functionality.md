# Unprotected admin functionality

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Proxy, Repeater), browser

## Goal
Find a hidden admin page and use it to delete a user ("carlos"), without logging in as an admin.

## Recon
The admin page had no link anywhere on the normal website. So I had to search for it instead of just clicking around. I tried:
1. Guessing common admin paths by typing them in the URL (`/admin`, `/administration`, `/dashboard`, etc.). None of them worked.
2. Checked `/robots.txt`, and found this:
   ```
   User-agent: *
   Disallow: /administrator-panel
   ```

`robots.txt` is a simple text file. It tells search engine bots which pages they should not crawl or show in search results. On its own, it is not a bug. But since it lists pages the site wants to hide from search engines, it can show us pages that are not meant to be found easily. This rule is only for bots. It does not stop a human from opening the page directly.

## Vulnerable endpoint
```
GET /administrator-panel
```

## Steps
1. I opened `/administrator-panel` directly in the browser, after finding it in `robots.txt`.
2. The page opened fully. It showed a list of users with delete buttons. I was not logged in.
3. I clicked delete next to `carlos`:
   ```
   GET /administrator-panel/delete?username=carlos
   ```
4. The user was deleted. This proved the admin page had no protection at all.

## Result
The admin page and its delete button worked with no login and no check at all. This confirmed the lab was solved.

## Why it works
The `/administrator-panel` page does not check if the user is logged in, and it does not check if the user is an admin. The developer only hid the link, instead of adding a real check. This is called "security through obscurity," which means hiding something instead of actually protecting it. Once someone finds the hidden path (here, through `robots.txt`), they can use the page freely, including actions that delete data.

## Impact
Any person, even without an account, can reach this page if they find the URL. They can then delete any user. This is a serious problem because it needs no password and no special trick, just knowing the URL.

## Remediation
- Never depend on a hidden or secret URL to keep a page safe.
- Add a real check on the server: confirm the user is logged in, and confirm they have the admin role, before showing the page or running any action.
- Be careful with `robots.txt`. It is public, so anyone can read it. If a page must stay hidden from search engines, it still needs its own login and permission check.

## Takeaways
- Always check `robots.txt` and similar files (`sitemap.xml`, `.well-known/security.txt`) on every target. Do this by habit, not only when told to.
- A page with no visible link is not a safe page. Someone can still find the link another way.
- Always test if a page actually checks permissions, instead of assuming it's safe just because it's not linked anywhere.
