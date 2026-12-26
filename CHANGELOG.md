# Changelog

## 0.1.1 (2026-12-26)

- Calendars now hand off to `platform-content`. The old target, `x-client-calendar`, is not published. Trigger case 10 updated to match, judged from the descriptions.

## 0.1.0 (2026-12-17)

- Initial release. Writes about 10 hook variants for posts, threads, LinkedIn posts and newsletter intros, scores each on five checks (mirror the reader, let them half-guess, one surprise, exact numbers, readable in one breath), and picks the one that passes all five, with a scorecard. Never invents numbers, results or stories; never posts.
- Source credit: George Writes (@georgewritess), X Article "Learn how to write scientifically addictive hooks in the next 7 minutes", https://x.com/georgewritess/status/2119450461300302195. Method restated in our own words.
- `scripts/hook_check.py`: mechanical checks for word count, long words, an estimated Flesch-Kincaid grade, and round vs sharp numbers. Standard library only.
- Tests: 22 script tests pass; `check_skill.py` 0 fail; 12 trigger cases reviewed by hand, not executed in a live session.
