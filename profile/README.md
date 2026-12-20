# Deedle

**Code review with no AI.** Deedle reads your code and follows names and values from the request to every place they are used: through your views and routes, into the database, and into your libraries' own code at the versions you install. It tells you what's wrong, how it knows, and how to fix it.

It maps your web app first: the libraries and versions you install, your routes and database models, and who can reach each route. Then it follows the calls each route makes to find what goes wrong. It works on monorepos too, app by app.

[Try it](https://deedle.dev), see an [example report](https://deedle.dev/example/django), or read [what it checks](https://deedle.dev/rules).

Your repository is not kept after a scan. A report keeps only the lines it quotes, and it is stored encrypted.

## What it covers

| Language | Frameworks |
|---|---|
| Python | Django, Flask, FastAPI |
| JavaScript and TypeScript | Express, Next.js |

It looks for security holes, slow database queries, code that breaks on a newer version of a library, and mistakes that stop the code from working as written.

## How a finding reads

- **What** is wrong, on the lines it is on.
- **How the scan knows:** the path from the request to that line, or the line in the library's own code that proves it.
- **The fix**, written into your code where it can be. Download every fix as one patch, or let Deedle open a pull request with them. The pull request needs write access to the repository.

## Why no AI

AI helps people write code quickly, but it can write code that looks right and isn't. An AI reviewer can slip the same way: it can miss a real problem, report one that isn't there, and give a different answer on the next run.

Every finding comes from a fixed rule. The same code always gets the same report from the same build, and each report names the build that made it. A rule can be wrong too, but it is wrong the same way every time, so it can be found and fixed.

Every rule is run on more than 2,000 public repositories before it ships, to find the cases it gets wrong. Each finding says how sure it is and why, so you can check it line by line.

## Free in beta

Every scan is free while Deedle is in beta. After the beta there will be a free tier, and paid plans for people who scan often.

Most scans take under 10 seconds. They run one at a time on a small server, so at busy times you may wait in a queue.

Found a false alarm? Tell us at [deedle.dev/feedback](https://deedle.dev/feedback). That helps the most.
