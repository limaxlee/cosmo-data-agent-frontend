# Update: Log out stays in the app, on "You are not logged in"

**Date:** 2026-12-08
**Branch / base:** `develop-261123`: commit `2c136df change the width of text
area`. On 2026-12-08 `src/` in the working tree is identical to that commit.
**Status:** not applied. Nothing in `src/` has been changed; this file is the
instruction set.

Two source files are touched: `src/lib/auth-client.ts` (301 lines in the
working tree described above) and `src/providers/user-provider.tsx` (322
lines). A third step brings `STRUCTURE.md` (719 lines) in line with them; it
is text only. Nothing else changes: not the backend, not this app's own
server routes, not `src/components/user-gate.tsx` or the two sidebars, not
the stand-ins in `dev/`, not the Dockerfile.

There are six edits in three steps. All line numbers refer to the files as
they are at the commit above, before any edit from this document is applied.
Within one file, edits are listed top to bottom, so each edit shifts the
numbers of the ones below it; the shifted numbers are given where that
happens. The "current code" block under every edit is copied verbatim from
the file and is the reliable anchor; search for it rather than trusting the
number once you have started editing.

**What was decided.** On 2026-12-08, after a walk-through of what "Log out"
does today: the person should end on the app's own screen "You are not logged
in", and nothing else. Of the two ways to get there, logging out in the
background was chosen over leaving for the login service with a return
address. Section 8 has the reasons.

**Other documents in this folder.**

- `update_login_screens_korean.md` (not applied on 2026-12-08) edits only
  `src/components/user-gate.tsx`, which this document does not touch. The two
  can be applied in either order. This document names the screens by their
  English text; once that one is applied, read "로그인되어 있지 않습니다" for
  "You are not logged in", "로그인" for "Log in", "다시 확인" for "Check
  again" and "로그아웃" for "Log out" on the approval screen. Three passages
  of that document describe the logout this change replaces: the point
  '"로그아웃" does what "Log out" did' in its section 2, which ends "and the
  browser goes to `/auth/logout`"; step 6 of its verify list ("The browser
  leaves the app for `/auth/logout`. Open the app's address again in the
  same tab."); and step 9, which begins "Log out as in step 6". After this
  change the browser does not leave, and the screen those steps are after is
  already there.
- `update_sidebar_flicker.md`, whose change is in the code, says in its
  section 2 ("Logout."), in the last point of its section 6 and in step 8 of
  its verify list that logging out leaves the page and so empties the kept
  session list. After this change the page stays and the list is still in
  memory. It is tied to the user id it was fetched for
  (`session-sidebar.tsx`, lines 60-66), so nobody else is shown it. See
  section 3.

**Checked before writing, without applying.** On 2026-12-08, outside the
repo:

- The six replacement blocks were applied, in order, to copies of the three
  files. Each "current code" block is found once, at the lines given. The
  results differ from the files by 28 added and 2 removed lines
  (`auth-client.ts`), 19 and 7 (`user-provider.tsx`), 15 and 1
  (`STRUCTURE.md`).
- A copy of the whole project with the two source files edited was
  type-checked with the project's TypeScript (5.8.3): no errors. The two
  edited files were linted with the project's ESLint (9.32.0) and its own
  configuration: no errors, no warnings.
- That copy was built for production and run in headless Chrome against the
  two stand-ins from `dev/`, unchanged. It was built with `next build
  --webpack`, because the copy's `node_modules` was a link to the project's
  and the default bundler refuses that. The source is the same either way.
  What was clicked and what came back is in section 3 and section 8.
- To see what happens when the login service does not cooperate, a small
  proxy was put between the app and the login stand-in for some runs. It
  could make a background `/auth/logout` answer 200 without ending anything,
  answer 500, not answer at all, or end the login and redirect to a second
  site. The stand-in itself was not edited.
- The edited `auth-client.ts` was also run by itself, with the login service
  played by a stub, to settle one question: whether the page can be left
  holding a pass after a logout. See section 8, "Why `forgetPass()` is called
  twice".

Not checked:

- **The real DICE login service.** It is not reachable from a development
  machine, and how its `/auth/logout` answers is not written down in this
  repository. This matters. Section 2 is about it, and section 10 ends with
  the check to make on the real site.
- Browsers other than Chrome.
- "Log out" in the mobile sheet. It calls the same `handleLogout` as the
  desktop menu, which closes the sheet first; only the desktop menu was
  clicked.
- The browser's Back button on "You are not logged in" after a logout that
  stayed in the app. By the code the address goes back one step and the
  screen stays, because `UserGate` draws it at every address.

---

## 1. Why

"Log out" sends the browser to `/auth/logout`. That address belongs to the
DICE login service, not to this app, so the person is left on a DICE page,
outside the app, and has to find the way back by themselves.

The app already has a screen for "nobody is logged in": "You are not logged
in", one sentence, "Log in" and "Check again". Today a person sees it for an
instant while the browser is leaving, and again only if they come back to the
app in the same tab.

This change makes "Log out" end there. The login is ended in the background,
and the person stays in the app, on that screen.

---

## 2. What it needs from the login service

Nothing has to be changed anywhere but in this repository. The page calls the
same two login-service addresses it already uses, `/auth/logout` and
`/auth/session`. They are on the same site as the app, so no cross-origin
setting is involved. The backend is not part of a logout, before or after.

What changes is **how** `/auth/logout` is asked. Today the browser navigates
to it. After this change the page requests it in the background and stays
where it is. The change therefore relies on one thing: that `GET
/auth/logout` does its whole job when it is requested that way.

The local stand-in does. For the real service there are three possibilities,
and only the real site can tell which one applies.

**It answers directly and that is all.** Then the change does everything
today's logout does.

**It redirects to Samsung SSO, to end the login there too.** The comment in
`auth-client.ts` says a logout ends "all of DICE and of Samsung SSO", so this
is likely. The DICE login then still ends: the first answer clears the DICE
cookie whether the request was a navigation or not, and the page ends on "You
are not logged in". That was measured with the proxy. But the request that
follows the redirect is then a background request from the DICE site to the
Samsung site, and a browser does not attach every cookie to such a request.
Measured in headless Chrome, with a second site standing in for Samsung SSO
and holding four cookies:

| Cookie on the other site | Sent when the browser navigates (today) | Sent with the background request (after) |
|---|---|---|
| `SameSite=None; Secure` | yes | yes |
| `SameSite=Lax` | yes | **no** |
| no `SameSite` attribute | yes | **no** |
| `SameSite=Strict` | no | no |

So unless Samsung SSO keeps its login in a `SameSite=None` cookie, the
Samsung side never learns who is logging out, and the Samsung login survives.
A browser set to block third-party cookies would not send the first row
either.

**It answers with a page that does more work in the browser** (a script, a
form that submits itself, a hidden frame). A background request receives that
page and runs none of it.

In the second and third case the person sees "You are not logged in", which
is true of DICE, but clicking "Log in" can take them straight back in without
a password for as long as the Samsung login lasts. So can the next person at
the same computer. Nothing in the frontend can repair that: ending a login on
another site in the background is exactly what the cookie rules above
prevent. The remedy would be the other way of doing this change, see section
8, "Why not leave and come back".

The page protects against one failure only: if the **DICE** login is still
there after the background request, or the login service cannot be asked, it
logs out the way it does today. It cannot see the Samsung login.

Section 10 ends with the check that tells the three cases apart on the real
site. It takes a minute and needs no tools. **Do it before this change goes
to people who share computers.**

---

## 3. Behavior after the change

### What looks different

**Clicking "Log out".** The three places that offer it are the account menu
at the bottom of the chat sidebar, the same menu in the admin area, and the
"Log out" button on the "Waiting for approval" screen.

| | Now | After |
|---|---|---|
| Right after the click | "You are not logged in" for an instant, while the browser leaves | the spinner for an instant |
| Then | a DICE page | "You are not logged in", the sentence, "Log in", "Check again" |
| Address | `/auth/logout` | the address the person was on, unchanged |
| What the tab requests | one page: `/auth/logout` | no page. Two background requests: `/auth/logout`, then `/auth/session` |

With the stand-in on the same machine the screen was up about a tenth of a
second after the click (106 ms, counted from opening the menu). On the real
site it takes as long as the login service needs for the two requests.

Measured from all three places. From the chat the address stayed `/chat/new`,
from the admin area it stayed `/admin`, and from the approval screen it
stayed where it was.

**The spinner in between.** It is the `loading` screen the app already shows
while it checks a login. With the background request held back on purpose,
the tab showed the spinner and the page had no button at all. If the login
service is slow, the spinner is what the person looks at for that long.
(Today it is "You are not logged in" that stands there while a slow login
service answers, and the DICE page comes after.)

**When the background way does not work.** If the login service still says
"logged in" after the request, or cannot be asked, the browser goes to
`/auth/logout` as it does today, and the person ends on the DICE page.
Measured with the proxy, three ways:

| A background `/auth/logout` ... | What the tab did |
|---|---|
| answers 200 but ends nothing | asked `/auth/session`, was told "logged in", navigated to `/auth/logout` |
| answers 500 | the same |
| gets no answer, and neither does `/auth/session` | navigated to `/auth/logout` |

In each of the three, going back in the browser afterwards showed "You are
not logged in" at the old address, with no trip to the login page. That is
what today's logout leaves behind too.

### What does not change

- **The screen itself.** `user-gate.tsx` is not edited. "You are not logged
  in" is the same screen, with the same two buttons, that a person gets today
  on coming back to the app after a logout.
- **"Log in".** It sends the browser to the login page, set to come back to
  the address the person is on. Measured: the tab asked for
  `/auth/login?callbackUrl=...` and then for `/chat/new`, and the app opened.
- **"Check again".** It asks the login service once. Still logged out: the
  spinner, one request to `/auth/session`, and the same screen, with no trip
  to the login page. Logged in again meanwhile (measured by logging in from a
  second tab first): the app opens without a page load.
- **A reload of the tab** ends on the same screen and does not go to the
  login page. Measured.
- **A new tab** has no memory of the click, so the app goes to the login page
  by itself there. Measured: `/chat/new`, `/auth/login?...`, `/chat/new`.
- **The mark.** `login_redirect_tried` in `sessionStorage` is set by the
  click, as today, and removed by the next login that succeeds, as today. It
  is what the three points above rest on.
- **The pass.** The page drops its copy at the click, as today. A pass
  already handed out stays valid at the backend until it expires, at most an
  hour later, as today. Nothing tells the backend about a logout, before or
  after this change.
- **Other tabs with the app open** are not told, as today. Each carries on
  until it next needs a pass, finds the login gone and goes to the login
  page by itself.
- **A different person after a logout.** They normally arrive through "Log
  in", which is a full page load. One path keeps the page: they log in
  somewhere else in the same browser and "Check again" is clicked here. That
  was measured with a second login ID: the app opened as the second person,
  without a page load, and asked the backend for the second person's chats.
  The session list the sidebar keeps in memory is tied to the user id it was
  fetched for, and saved drafts are removed when a different person arrives
  (`rememberPerson`, not touched).
- **Everything about getting in.** The start sequence, the hourly trip
  through the login page, and what the page does when the backend answers
  `account_inactive` or `user_mismatch` are not touched.
- **The mobile sheet** still closes before the logout starts.
  `handleLogout` in `session-sidebar.tsx` is not edited.
- **Labels.** "Log out" reads the same in all three places.

### Why the rest cannot change

The edits are one function body, `logout()`, one new function it calls,
`endLogin()`, one import line and two comments. A search of `src/` finds
`logout` in three callers and nowhere else:

| Caller | Line |
|---|---|
| `src/components/chat/session-sidebar.tsx`, `handleLogout` | 274 |
| `src/components/admin/admin-sidebar.tsx`, the menu entry | 304 |
| `src/components/user-gate.tsx`, the approval screen | 90 |

None of them is edited, and `logout` keeps its type, `() => void`.

`endLogin()` is new and is called from one place. It uses `isLoggedIn()`,
which is not edited, and `LOGOUT_URL`, whose value is not edited.

No state is added. `logout()` moves between `loading` and `signed-out`,
which both exist, and `UserGate` already draws both. Going from the app to
`loading` is not new either: it is what happens every time a login has ended
and the check runs again (`checkAgain`, called from the listener). In every
state but `ready` the app is not rendered at all, so its polling stops, as
the comment at the top of `UserGate` says.

The listener that reacts to what `apiFetch()` notices ignores everything
unless the status is `ready`. A request of the app that comes back refused
while the logout is on its way therefore starts nothing.

No storage key, timer or event listener is added. The server never runs
`logout()`: it only runs from a click.

---

## 4. Summary of edits

| Step | File | Current lines | Change |
|---|---|---|---|
| 1a | `src/lib/auth-client.ts` | 268-272 | the comment above `LOGOUT_URL`; new `endLogin()` after it |
| 2a | `src/providers/user-provider.tsx` | 12-23 | import `endLogin` |
| 2b | `src/providers/user-provider.tsx` | 31 | the comment on `"loading"` |
| 2c | `src/providers/user-provider.tsx` | 290-300 | `logout()` |
| 3a | `STRUCTURE.md` | 218-220 | new part "What happens when a person logs out" |
| 3b | `STRUCTURE.md` | 231 | the `loading` row of the table of states |

No new file. No new package. No text a person reads on screen and no
`className` changes. `LOGOUT_URL` keeps its name and its value.

`auth-client.ts` ends at 327 lines, `user-provider.tsx` at 334,
`STRUCTURE.md` at 733.

---

## 5. Step 1: `src/lib/auth-client.ts`

### 1a. Lines 268-272: the comment above `LOGOUT_URL`, and `endLogin()`

The block is in the last part of the file, "Login and logout addresses",
between `loginUrl()`, which ends on line 266, and the comment of
`loginWasTried()`, which starts on line 274. The empty lines 267 and 273
stay.

**Current code:**

```ts
/**
 * Logs the person out of all of DICE and of Samsung SSO, and lands on a DICE
 * page. A navigation as well, used exactly like this, without parameters.
 */
export const LOGOUT_URL = `${AUTH}/logout`;
```

**Replace with:**

```ts
/**
 * Logs the person out of all of DICE and of Samsung SSO. Used exactly like
 * this, without parameters. Navigated to, it lands on a DICE page. endLogin()
 * below asks for it in the background instead, so the person stays in the
 * app; it is navigated to only when that did not end the login.
 */
export const LOGOUT_URL = `${AUTH}/logout`;

/**
 * Ends the login without leaving the page: asks for LOGOUT_URL in the
 * background, then asks the login service whether the login is gone. True
 * when it is. Never throws.
 *
 * The answer to the first request is not looked at. It can be a page, or a
 * redirect to another site whose answer this page may not read, and neither
 * says whether the login ended. /auth/session does.
 */
export async function endLogin(): Promise<boolean> {
  try {
    await fetch(LOGOUT_URL, { credentials: "include", cache: "no-store" });
  } catch {
    // Not reached, or not readable. The check below decides.
  }

  try {
    return !(await isLoggedIn());
  } catch {
    // The login service cannot be asked, so the login is not known to be gone.
    return false;
  }
}
```

The line `export const LOGOUT_URL = ...` is the same in both. Only the
comment above it is reworded, and the function is new.

`isLoggedIn()` is declared on line 63 of the same file and is used as it is.
No import is added to this file.

After this edit the file has 327 lines, and `loginWasTried()` and the two
functions after it are 26 lines further down.

---

## 6. Step 2: `src/providers/user-provider.tsx`

### 2a. Lines 12-23: import `endLogin`

One name is added to the import from `@/lib/auth-client`, in the
alphabetical place the list already keeps: after `clearLoginTried`.

**Current code:**

```ts
import {
  LOGOUT_URL,
  LoginEndedError,
  clearLoginTried,
  fetchWithPass,
  forgetPass,
  isLoggedIn,
  loginUrl,
  loginWasTried,
  markLoginTried,
  onLoginEvent,
} from "@/lib/auth-client";
```

**Replace with:**

```ts
import {
  LOGOUT_URL,
  LoginEndedError,
  clearLoginTried,
  endLogin,
  fetchWithPass,
  forgetPass,
  isLoggedIn,
  loginUrl,
  loginWasTried,
  markLoginTried,
  onLoginEvent,
} from "@/lib/auth-client";
```

`LOGOUT_URL` stays in the list: `logout()` still navigates to it when the
background way did not work. From here on every line of the file is one
further down.

### 2b. Line 31 (32 after 2a): the comment on `"loading"`

In the `LoginStatus` type. The state now also covers the moment between the
click on "Log out" and the answer.

**Current code:**

```ts
  | "loading" // the check is running
```

**Replace with:**

```ts
  | "loading" // the check is running, or a logout is on its way
```

A comment only. The type is the same.

### 2c. Lines 290-300 (291-301 after 2a): `logout()`

Inside `UserProvider`, between the effect that listens to `onLoginEvent`,
which ends on line 288, and the `return` of the component, which starts on
line 302.

**Current code:**

```ts
  const logout = useCallback(() => {
    // The mark stops the app from logging straight back in if the person
    // returns to it in this tab. The pass is dropped and the app is taken off
    // the screen before leaving, so a page the browser later restores from
    // its history holds no pass and shows the "Log in" button.
    markLoginTried();
    forgetPass();
    apply({ status: "signed-out", user: null });

    window.location.assign(LOGOUT_URL);
  }, [apply]);
```

**Replace with:**

```ts
  const logout = useCallback(() => {
    // The mark stops the app from logging straight back in: with it set,
    // "Check again" and a reload of this tab end on the "Log in" button, not
    // on the login page. The pass is dropped and the app is taken off the
    // screen first. The spinner shows while the login service is asked. It
    // has no button, so nothing can start a login half-way through.
    markLoginTried();
    forgetPass();
    apply(LOADING);

    endLogin().then((ended) => {
      // A request the app still had on its way can have fetched a new pass in
      // the meantime. It is dropped too, so the page holds none from here on.
      forgetPass();
      apply({ status: "signed-out", user: null });

      // Still logged in, or the login service did not answer: log out the way
      // that leaves the app. The screen above is already up, so a page the
      // browser later restores from its history shows the "Log in" button.
      if (!ended) window.location.assign(LOGOUT_URL);
    });
  }, [apply]);
```

What is the same in both: the first line, `markLoginTried();`,
`forgetPass();`, `apply({ status: "signed-out", user: null });`,
`window.location.assign(LOGOUT_URL)` and the last line with its dependency
list. What is new: `apply(LOADING);`, the call to `endLogin()`, the second
`forgetPass();` and the `if (!ended)` in front of the navigation.

`LOADING` is the constant declared on line 80 of this file,
`{ status: "loading", user: null }`. `checkAgain` uses it the same way.

Three things to get right when doing it by hand instead of pasting the
block:

- **`apply(LOADING)` comes before `endLogin()`, and `apply({ status:
  "signed-out", ... })` moves inside the `.then`.** If the `signed-out` line
  is left where it is today, the screen with its two buttons is up while the
  logout is still on its way. Section 8 says what goes wrong then.
- **Both `forgetPass()` calls are needed.** The one inside the `.then` looks
  like a repeat of the one above it. It is not; see section 8.
- **`[apply]` stays as it is.** `endLogin`, `forgetPass`, `markLoginTried`,
  `LOADING` and `LOGOUT_URL` come from outside the component and do not
  belong in the list.

After the three edits the file has 334 lines and `logout()` is on lines
291-312.

---

## 7. Step 3: `STRUCTURE.md`

Text only. The "Login" part of the file describes what happens when a person
opens the app and has nothing on logging out.

### 3a. Lines 218-220: add "What happens when a person logs out"

A new part goes between the paragraph about the hourly trip through the
login page, which ends on line 218, and the heading "Where the code is" on
line 220.

**Current code:**

```md
the box because every keystroke is saved as a draft.

### Where the code is
```

**Replace with:**

```md
the box because every keystroke is saved as a draft.

### What happens when a person logs out

"Log out" does not leave the app.

1. The page drops the pass, marks the tab (`login_redirect_tried`, below) and
   shows the spinner.
2. It asks the login service for `GET /auth/logout` in the background, then
   for `GET /auth/session`, to learn whether the login is gone.
3. Gone: the page shows "You are not logged in", at the address the person was
   on. "Log in" goes to the login page, "Check again" asks the login service
   once more. Neither happens by itself.
4. Not gone, or the login service did not answer: the page navigates to
   `/auth/logout`, which lands on a DICE page.

### Where the code is
```

The first and the last line of the block are the same in both. Fourteen
lines are added between them.

### 3b. Line 231 (245 after 3a): the `loading` row

In the table of states, under "Where the code is".

**Current code:**

```md
| `loading` | the check is running | a spinner |
```

**Replace with:**

```md
| `loading` | the check is running, or a logout is on its way | a spinner |
```

Two sentences elsewhere in the file mention a logout and stay true as they
are: the list of login-service addresses on lines 210-212, and the row for
`login_redirect_tried` on line 242, which ends "Logout sets it too, so the
app does not log straight back in".

---

## 8. Design notes

- **Why the spinner first, and not the screen at once.** "You are not logged
  in" has two buttons. For the moment the logout is on its way the login is
  still alive, and both would do the wrong thing: "Check again" would find
  it, open the app again and remove the mark, and a moment later the logout
  would land underneath a running app. "Log in" would race the logout to the
  login service. The spinner has no button. It is the screen the app already
  shows whenever it is waiting for the login service, and with the stand-in
  it was on screen for a tenth of a second at most.
- **Why `/auth/session` is asked afterwards.** The answer to `/auth/logout`
  cannot be trusted to say whether the login ended. It can be a page, an
  error, or a redirect to another site, whose answer the browser does not
  let the page read at all. `fetch` then fails although the DICE login is
  gone. `/auth/session` is the address that says, in so many words, whether
  there is a login, and it is the one the app already believes at the start.
  With the proxy redirecting to another site the request to `/auth/logout`
  failed in exactly that way, `/auth/session` said "not logged in", and the
  page ended on "You are not logged in".
- **Why it falls back to leaving.** If the login is still there, showing "You
  are not logged in" would be untrue, and "Check again" would bring the app
  straight back. Navigating to `/auth/logout` is the logout that has always
  worked, so the worst this change can do is what the app does today. It
  costs one line and needs no new screen and no new text.
- **Why `forgetPass()` is called twice.** The first call is at the click. But
  the app can still have a request on its way at that moment, for example the
  reload of the session list that follows a rename. If such a request needs a
  pass while the login is still alive, it fetches one, and the page keeps it:
  `getPass()` only refuses to keep a pass that was already being fetched
  when `forgetPass()` ran. Today that hardly matters, because the page is
  about to be thrown away. After this change the page lives on. If someone
  then logs in elsewhere in the same browser and "Check again" is clicked
  here, the check would send that pass to the backend, which would answer
  for the person who had just logged out. Run on the edited `auth-client.ts`
  by itself, with a request arriving while the logout was on its way:

  | | With both calls | Without the second |
  |---|---|---|
  | The straggling request | gets a new pass | gets a new pass |
  | The page after the logout | holds no pass; `getPass()` asks the login service and is refused | still holds that pass and hands it out without asking |

  The second call drops it. A request that turns up even later finds the
  login gone and gets no pass.
- **Why there is no `.catch` on `endLogin()`.** It cannot reject: both of its
  requests are inside a `try`. That is also why it returns a plain yes or
  no.
- **Why `.then` and not `async`.** `logout` is handed to `onClick` in two
  places as it is, and its type in the context is `() => void`. A `.then`
  keeps both true, and it is how this file already writes the same thing
  (`start().then(apply)` in `checkAgain`).
- **Why `endLogin()` lives in `auth-client.ts`.** That file is where every
  request to the login service is made, and its first comment says so. The
  provider decides what to show; it does not call `fetch` itself anywhere.
- **Why the request looks the way it does.** `GET`, `credentials: "include"`
  and `cache: "no-store"` are what `isLoggedIn()` and the request for a pass
  use. Redirects are followed, which is the default, so that a login service
  that passes the logout on to another site gets as far as a background
  request can get.
- **Why nothing limits the wait.** A login service that takes long keeps the
  spinner up for that long. Today a slow one keeps the person waiting for the
  DICE page in the same way. A limit would need a decision about what to
  show when it runs out, and there is no true thing to say at that point.
- **Why the address is left alone.** `UserGate` never changes the address,
  because it is what the login page comes back to. A person who logs out on
  a chat and logs in again is back on that chat.
- **Why not leave and come back.** The other way is to keep navigating to
  `/auth/logout` and hand it a return address, as `loginUrl()` does for the
  login page. The browser then visits DICE and Samsung SSO for real, every
  cookie is sent, and the person lands back on "You are not logged in". It
  was not chosen because the person does leave the app for a moment, and
  because the login service would have to accept a return address on
  logout, which the comment in the code ("without parameters") suggests it
  does not do today. If the check in section 10 shows that the Samsung login
  survives a background logout, this is the way that fixes it, and it needs
  the DICE team.

---

## 9. Not part of this change

- **The Samsung SSO login.** Whether it ends depends on the login service
  and on Samsung's cookies, not on this code. See section 2.
- **A label for the wait.** The spinner's label for screen readers is
  "Checking your login" (`user-gate.tsx`, line 44), also while a logout is on
  its way. Nothing is drawn but the spinner. Left as it is, because
  `user-gate.tsx` is not part of this change.
- **The words on the screen.** They are the ones `user-gate.tsx` has, English
  today and Korean once `update_login_screens_korean.md` is applied.
- **Emptying the sidebar's kept list on logout.** Not needed: the list is
  ignored for any other user id. If it is ever wanted, the place is
  `handleLogout` in `session-sidebar.tsx`.
- **The address after a logout on someone's chat.** It stays `/chat/<id>`.
  If a different person then logs in from that screen, the login page brings
  them back to that address, the backend does not give them the chat, and
  the chat page shows the banner it shows for any chat it cannot load. This
  is what the code does for that case today as well, where it takes the
  Back button and "Log in" to get there. It was not tried.
- **Telling the other tabs.** A tab that still has the app open keeps
  working until it next needs a pass. Making a logout reach every tab at
  once would be a separate change.
- **Telling the backend.** There is no logout address on the backend, and a
  pass is good until it expires. Unchanged.
- **The stand-in.** `dev/mock-login-service.mjs` answers `/auth/logout` with
  200 and a page, which works with this change as it is. It cannot play a
  login service that redirects or fails; the runs for those used a proxy
  outside the repo. A switch for it could be added to the stand-in
  separately.
- **The texts in the other two documents** named at the top. They were not
  edited.

---

## 10. How to verify

Type-check and lint first; both must be clean:

```
npx tsc --noEmit -p tsconfig.json
npx eslint src/lib/auth-client.ts src/providers/user-provider.tsx
```

Then confirm the edits are the ones listed and nothing else:

```
git diff --stat -- src
```

should name two files, `src/lib/auth-client.ts` with 28 insertions and 2
deletions and `src/providers/user-provider.tsx` with 19 and 7: 47 insertions
and 9 deletions in all.

```
grep -rn "endLogin" src
```

should print four lines: the mention in the comment above `LOGOUT_URL`, the
declaration, the import and the call.

```
grep -n "window.location.assign(LOGOUT_URL)" src/providers/user-provider.tsx
```

should print one line, and it must begin with `if (!ended)`.

```
grep -n "forgetPass();" src/providers/user-provider.tsx
```

should print four lines: the two that were there (in `notLoggedIn` and in
the listener) and two in `logout()`.

With the two stand-ins running (see "Running locally" and "Trying the admin
area locally" in `STRUCTURE.md`), in a desktop-width window with the
browser's network panel open and "Preserve log" ticked:

1. **Log out from the chat.** Open the account menu at the bottom of the
   sidebar and click "Log out". The spinner shows for a moment, then "You are
   not logged in" with "Log in" and "Check again". The address has not
   changed. The network panel shows two new rows of type fetch,
   `/auth/logout` and `/auth/session`, and no new document. The terminal of
   the login stand-in prints `GET /auth/logout -> 200 (logged out)` and then
   `GET /auth/session -> 200 (not logged in)`.
2. **"Check again".** Click it. The spinner, then the same screen. One more
   `/auth/session` row, nothing else, and no trip to the login page.
3. **Reload.** Press F5. The same screen again, not the login page.
4. **A new tab.** Type the app's address into a new, empty tab (not a
   duplicate of this one). It goes to the login page by itself and opens the
   app.
5. **"Check again", logged in again.** Back in the first tab, click "Check
   again". The app opens, without a page load, as the person who logged in
   in step 4.
6. **"Log in".** Log out again as in step 1, then click "Log in". The browser
   goes to the login page and comes back to the same address, in the app.
7. **From the admin area.** As an admin, open `/admin` and log out from the
   menu at the bottom of its sidebar. The same screen, and the address is
   still `/admin`.
8. **From the approval screen.** Start the fake backend with
   `FAKE_IS_ADMIN=0` and `FAKE_IS_ACTIVE=0`, open the app, and click "Log
   out" under "Waiting for approval". The same screen.
9. **The spinner.** In the network panel set throttling to a slow profile
   and log out. The spinner stays up until both requests are answered, and
   there is nothing to click meanwhile.
10. **The logout that does not work.** The stand-in cannot fail on its own,
    so stop it, with the app open and logged in, and click "Log out". Both
    background requests fail and the browser goes to `/auth/logout`, where
    nothing answers. That address in the address bar is the point: the page
    did not claim a logout it could not confirm. (Run with a proxy that
    failed only the background requests, not in this exact form.) The login
    itself is still alive after this step, because nothing was there to end
    it; start the stand-in again before going on.
11. **The rest still works.** Log in, open a chat, send a message, rename a
    chat, switch theme. Nothing in this change touches any of it; this is
    the check that nothing was pasted into the wrong place.

**On the real site, before this reaches people who share computers.** This
is the check section 2 asks for. It compares the logout of today with the new
one, so do the first half on the code as it is now.

1. With today's code: log in, click "Log out", go back to the app and click
   "Log in". Note what happens. Either Samsung SSO asks for the ID and
   password again, or the app opens without asking.
2. With this change applied: log in, click "Log out". The screen must be "You
   are not logged in". Click "Log in". The same thing must happen as in
   step 1.
3. If Samsung SSO asked in step 1 and does not ask in step 2, the background
   logout ends the DICE login and leaves the Samsung login alive. Do not
   ship the change as it is. Take it out again by putting the six "current
   code" blocks back, and see section 8, "Why not leave and come back".
4. If it helps to see why: in the network panel, the row `/auth/logout`
   shows what the real service answers. Status 200 and nothing after it is
   the first case of section 2. Status 302, followed by a row for another
   site, is the second.
