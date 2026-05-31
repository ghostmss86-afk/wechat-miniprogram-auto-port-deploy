# Repository Agent Rules

## WeChat Mini Program Rules

- Before modifying WeChat Mini Program API, component, permission, upload, deployment, CloudBase, review, or release behavior, check current official documentation.
- Before nontrivial work, run `npm run wx:learn -- "<task context>"` when an experience ledger exists.
- For local credential setup, run or reference `npm run wx:secrets-init`.
- Do not commit or print `.env.local`, private key files, AppSecret, payment keys, `session_key`, API tokens, or user privacy data.
- Do not place AppSecret, payment merchant keys, or `session_key` in Mini Program frontend code.
- After script or rule changes, run `node --check scripts/*.js`, `npm run wx:secrets-init`, and `npm run wx:health-check`.
- Deployment behavior must keep review and release boundaries explicit: no bypassing review, no approval guarantees, no forged qualifications, and no hidden data collection.

## Update Guardian Rules

- Run `npm run wx:health-check` before changing deployment, upload, privacy, login, payment, CloudBase, or `miniprogram-ci` behavior.
- If official documentation sources are unavailable, use Conservative Mode for dependent tasks.
- If a high-risk official change appears, require human confirmation before changing API, privacy, upload, review, CloudBase, or deployment logic.
- Do not upgrade dependency behavior automatically from a report alone; confirm release notes and impact first.

## GitHub Publishing Rules

- Keep README answer-first, keyword-rich, and useful for WeChat Mini Program developers.
- Keep repository topics focused on WeChat Mini Program, miniprogram-ci, Codex Skill, Taro, uni-app, CloudBase, CI/CD, migration, automation, security, and privacy.
- Do not publish local artifacts, experience ledgers, private configs, `.env*`, or `.wechat-private/`.
