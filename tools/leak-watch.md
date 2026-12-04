# Leak Watch

Checks a list of companies against public ransomware leak-site trackers and writes a dated
Markdown report, flagging exact hits and "possible" mentions separately.

- Repo: https://github.com/akshithrao20/leak-watch
- Sources: RansomLook (primary), ransomware.live (fallback; reported as unavailable when down)
- Design: 24 h cache, 1.5 s per-site rate limit, retries on 429/5xx with Retry-After
- Tests: 31 offline tests with a fake HTTP session
- Lesson learned: a real run caught a parsing bug ("Acme, Inc." read as the domain "inc."),
  fixed with a domain check and regression tests
