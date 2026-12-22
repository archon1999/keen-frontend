# KEEN.uz frontend

An Angular classroom for programming courses. Teachers can open a group, select a student and inspect a calendar of daily results. Students can browse problems and view contest standings.

[Full project](https://github.com/archon1999/keenuz) · [Django API](https://github.com/archon1999/keen-backend) · [App routes](src/app/app.routing.ts)

## What happens when a teacher selects a student?

1. The [home template](src/app/modules/home/home.component.html) chooses a dashboard for the signed-in user. The [groups component](src/app/modules/home/dashboard/teacher/groups/groups.component.ts) loads the groups and sorts each class by score.
2. Selecting a [student row](src/app/modules/home/dashboard/teacher/groups/group/group.component.html) calls [`showStudent`](src/app/modules/home/dashboard/teacher/groups/group/group.component.ts). The dialog receives the selected student and group.
3. The [student card](src/app/modules/home/dashboard/teacher/groups/group/student-card/student-card.component.ts) requests the student’s results. It uses each day’s status to choose a calendar color and a translated tooltip.

## Routes worth exploring

| Route | What to look for |
| --- | --- |
| `/problems` | The [catalog](src/app/modules/problems/problems.component.ts) requests a page of problems through the shared HTTP client. |
| `/problems/problem/:id` | The [problem page](src/app/modules/problems/pages/problem/problem.component.ts) stores the selected tab in the URL. Add `?tab=attempts` to select the [attempts tab](src/app/modules/problems/pages/problem/problem.component.html). This version displays only its heading. |
| `/contests/:id` | The [standings page](src/app/modules/contests/pages/contest-standings/contest-standings.component.ts) fetches contest details from the API. Its problem list and leaderboard rows are examples embedded in the component. |

## Local development

The [package manifest](package.json) lists Angular 17, TypeScript 5.2 and Bootstrap 4.6. Use the project’s local Angular CLI. The [development environment](src/environments/environment.ts) holds the API and WebSocket addresses.

The [HTTP service](src/app/shared/services/api.service.ts) adds `/api/` to `apiUrl`. For example, with `apiUrl` set to `http://localhost:8000`, the catalog requests `http://localhost:8000/api/problems`.

With the dependencies installed, run `npx ng serve` to start the UI or `npm run build` to compile it. A running backend is needed for sign-in and classroom data.

## Project team

Nazarbek Baltabaev (lead developer) · Murodjon Davronov (project manager) · Olimboy Shavkatov (UI/UX designer)
