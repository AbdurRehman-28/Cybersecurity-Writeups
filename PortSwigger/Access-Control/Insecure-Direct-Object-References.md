# Insecure direct object references

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Proxy, Repeater), browser

## Goal
Find carlos's password by accessing another user's chat transcript, stored and retrieved via a static, sequential URL.

## Vulnerable endpoint
```
POST /download-transcript/<number>.txt
```

## Steps
1. Used the live chat feature, sent a message, then clicked "view transcript," which downloaded a file named with an incrementing number (e.g., `5.txt`).
2. Noted that transcripts are requested via `/download-transcript/<number>.txt`, with no apparent check on which number belongs to the current user.
3. Changed the number in the request to a lower value, `1.txt`, and resent the request.
4. The server returned a different user's chat transcript, which contained a conversation where the user had been tricked by the chat agent into stating their password out loud, revealing carlos's password.

## Payload
```
POST /download-transcript/1.txt HTTP/2
Host: <lab-host>
Cookie: session=...
```

## Result
The response contained another user's full chat transcript, including the line where they stated their password in plain text, confirming the lab was solved.

## Why it works
Chat transcripts are stored on the server's file system and retrieved using a simple, sequential, predictable identifier (an incrementing number) with no check that the requester owns that particular transcript. Any authenticated user can request any other transcript just by changing the number, exposing whatever sensitive content happens to be in it, in this case a password the victim typed during a social-engineering-style chat.

## Impact
Any user can read any other user's private chat transcript by iterating through transcript numbers, exposing whatever sensitive data those conversations may contain, including credentials in this case.

## Remediation
- Never use a predictable, sequential identifier as the sole means of referencing a private resource.
- Verify server-side that the requesting user is authorized to access the specific transcript requested, tying transcripts to the owning user's session rather than a guessable file number.
- Use random, unguessable identifiers (e.g., UUIDs) as a secondary mitigation, combined with a proper ownership check as the real fix.

## Takeaways
- Sequential or incrementing identifiers in file-download or resource-retrieval endpoints are a strong signal to test for IDOR by simply changing the number.
- Sensitive data can end up in unexpected places, like chat transcripts, so any feature storing user-generated content is worth checking for access control gaps.
