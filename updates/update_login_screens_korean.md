# Update: Korean text on the login screens

**Date:** 2026-12-08
**Branch / base:** `develop-261123`: commit `2c136df change the width of text
area`. On 2026-12-08 `src/` in the working tree is identical to that commit.
**Status:** not applied. Nothing in `src/` has been changed; this file is the
instruction set.

The only file touched is `src/components/user-gate.tsx`, 107 lines long in
the working tree described above. It draws the screens a person sees instead
of the app while they are not logged in and approved. Every edit is text a
person reads on four of those screens: three titles, four sentences and five
button labels. No statement, hook, handler, condition, class or element is
added, removed or moved.

There are four steps, one per screen, top to bottom in the file. Each
replaces one block whole. Steps 1a, 1b and 1d replace lines one for one.
Step 1c turns a sentence that takes two source lines into one that takes one,
so everything below it moves up by one line; the shifted numbers are given at
step 1d. The file ends at 106 lines. The "current code" block under every
step is copied verbatim from the file and is the reliable anchor; search for
it rather than trusting the number once you have started editing.

No other document in this folder edits this file. Two name these screens by
their English text: `update_sidebar_flicker.md` ("Waiting for approval" and
"Check again", in its section 2 and in step 7 of its verify list) and
`update_session_open_blank.md` ("Could not check your login", in its verify
list). After this change read the Korean text from the table below there.

**Where the wording comes from.** It was agreed on 2026-12-08. The approval
screen was previewed first, in both themes; the other three followed the same
day. "Check again" on the "not logged in" screen takes the label agreed for
the same button on the approval screen.

| Screen | Now | Korean |
|---|---|---|
| On the way to the login page | Going to Samsung SSO... | Samsung SSO로 이동 중... |
| Not logged in | You are not logged in | 로그인되어 있지 않습니다 |
| | Log in with Samsung SSO to use Data Agent. | Data Agent를 사용하려면 Samsung SSO로 로그인하세요. |
| | Log in | 로그인 |
| | Check again | 다시 확인 |
| Waiting for approval | Waiting for approval | 승인 대기 중 |
| | An administrator has to approve your account before you can use Data Agent. | 관리자가 계정을 승인해야 Data Agent를 사용할 수 있습니다. |
| | Check again | 다시 확인 |
| | Log out | 로그아웃 |
| Login check failed | Could not check your login | 로그인 상태를 확인하지 못했습니다 |
| | The login service or the server did not answer. | 로그인 서비스 또는 서버가 응답하지 않았습니다. |
| | Try again | 다시 시도 |

Korean only. There is no switch between languages.

**Checked before writing, without applying.** On 2026-12-08, outside the
repo:

- The four replacement blocks of section 4 were applied, in order, to a copy
  of the file. Each "current code" block is found once, at the lines given,
  and the result differs from the file by 12 added and 13 removed lines.
- Both versions were compiled with the project's TypeScript (5.8.3) and
  rendered with the project's React (19.1.0), once for each of the six login
  states. For `loading` and `ready` the two versions produce byte-identical
  markup. For `redirecting`, `signed-out`, `pending` and `error` they produce
  the same elements with the same classes and attributes, and every button
  carries the same handler as before, in the same order. Only the text
  differs.
- The whole project was type-checked with the edited file held in memory: no
  errors, the same as without the edit.
- The sizes in section 2 were measured in headless Chrome on the four screens
  as a production build of this tree serves them, with the Korean text put
  into the page by script. For each screen, the markup the build serves is
  the markup the current file renders, and the page with the Korean text put
  in is the markup the edited file renders, compared character for character.

The edited file has not been run inside the app itself; section 7 is the
list for that.

---

## 1. Why

The greeting on the chat page and its suggested questions are Korean. The
screens a person passes before they get there are not. Someone who logs in
for the first time is not approved yet, so the first thing the app tells them
is "Waiting for approval", in English, and that stays in front of them until
an admin has activated the account. On the way there they pass "Going to
Samsung SSO...". Later they meet "You are not logged in" after logging out,
and "Could not check your login" when the login service is not answering.

This change puts the text of those four screens in Korean.

---

## 2. Behavior after the change

### What looks different

**The text.** As in the table above. Each screen keeps its layout: a title,
one sentence, and its buttons, centred in the window.

**Sizes.** Measured in a window 1440 x 900. The box that holds a screen is
384px wide (`max-w-sm`).

| Screen | Block now | Block after |
|---|---|---|
| On the way to the login page | one line, 20px high | the same |
| Not logged in | 168px high, top 366px from the top of the window | the same |
| Waiting for approval | 224px high, top at 338px | 204px high, top at 348px |
| Login check failed | 116px high, top at 392px | the same |

Three of the four do not move by a pixel: their English sentence is on one
line and so is the Korean one. The approval screen is the exception. Its
English sentence takes two lines and the Korean one takes one, so the block
is 20px shorter, and being centred it starts 10px lower and ends 10px
higher. Titles are 28px high and buttons 36px high and as wide as the box,
before and after.

**The letters.** Inter, the app's font, has no Korean letters, so the browser
draws them in the machine's own Korean font, exactly as it already does for
the greeting on the chat page. "Data Agent", "Samsung SSO", the login ID and
the punctuation stay in Inter. How wide a line is depends on that font. The
machine these were measured on draws Korean in Noto Sans KR; Malgun Gothic,
the font Windows comes with, was measured by asking for it.

| Line | Now | Noto Sans KR | Malgun Gothic |
|---|---|---|---|
| Samsung SSO로 이동 중... | 166px | 166px | 170px |
| 로그인되어 있지 않습니다 (title) | 199px | 212px | 230px |
| Data Agent를 사용하려면 Samsung SSO로 로그인하세요. | 297px | 351px | 366px |
| 승인 대기 중 (title) | 190px | 102px | 110px |
| 관리자가 계정을 승인해야 Data Agent를 사용할 수 있습니다. | two lines | 359px | 381px |
| 로그인 상태를 확인하지 못했습니다 (title) | 253px | 291px | 315px |
| 로그인 서비스 또는 서버가 응답하지 않았습니다. | 307px | 281px | 304px |

Every line fits in the 384px box with either font. The tightest is the
approval sentence in Malgun Gothic, with 3px to spare. For that sentence the
width was measured again at display scalings from 75% to 300%, with both
fonts, and did not change, so the 3px are enough: a zoomed browser or a
laptop set to 125% does not push it onto a second line.

**Narrow windows.** The box is the window less 32px, up to 384px. From 416px
up the box is at its full width and nothing below applies. A line goes to
two lines when the box is narrower than the line:

| Line | English now | Noto Sans KR | Malgun Gothic |
|---|---|---|---|
| "Not logged in" sentence | under 329px | under 384px | under 398px |
| Approval sentence | always two lines | under 391px | under 414px |
| "Login check failed" title | under 285px | under 323px | under 347px |
| "Login check failed" sentence | under 340px | under 314px | under 336px |

These are window widths, worked out from the line widths above. They agree
with what was measured at 430, 416, 400, 390, 375, 360 and 320px. A second
line makes the block taller, by 20px for a sentence and 28px for a title,
the same as it does for the English text today.

Where a line ends is decided the way browsers decide it for Korean, which is
anywhere, also inside a word. Measured with Noto Sans KR:

| Window | First line / second line |
|---|---|
| 375px | Data Agent를 사용하려면 Samsung SSO로 로그인하세 / 요. |
| 390px, 375px | 관리자가 계정을 승인해야 Data Agent를 사용할 수 있습니 / 다. |
| 360px | 관리자가 계정을 승인해야 Data Agent를 사용할 수 있 / 습니다. |
| 320px | 로그인 상태를 확인하지 못했습니 / 다 |

The English text always breaks between words. Section 6 has the one-class
change that makes the Korean text do the same; it is left out here because
only the text was asked for. None of the widths tried, from 320px to 1440px,
gets a horizontal scrollbar on any of the four screens.

**Colours.** None change. In light a filled button is blue with white text,
in dark it is near-white with dark text, as now.

### What does not change

- **When each screen shows.** The four conditions on `status` are untouched:
  `redirecting` while the browser is on its way to the login page,
  `signed-out` when there is no login and this tab was already sent there
  once, `pending` when the person is logged in and not approved, and the
  last one when the login service or the backend could not be asked.
- **"로그인" does what "Log in" did.** It sends the browser to the login
  page, set to come back to the address the person is on.
- **"다시 확인" does what "Check again" did, on both screens.** It runs
  `checkAgain`: the spinner, the same start sequence, and then whatever
  screen the answer leads to.
- **"다시 시도" does what "Try again" did.** It also runs `checkAgain`.
- **"로그아웃" does what "Log out" did.** It runs `logout`: the pass is
  dropped, the tab is marked so it does not log straight back in, and the
  browser goes to `/auth/logout`.
- **The login ID line** on the approval screen. Still `{userId}`.
- **The app name in the two sentences.** Still `APP_TITLE`, so it follows
  `NEXT_PUBLIC_APP_TITLE` as before.
- **The spinner.** The `loading` screen and its "Checking your login" label
  are not touched.
- **The app itself.** In `ready` the file returns its children as before.
- **The buttons themselves.** Same components, same classes, same size, same
  hover and keyboard focus ring.
- **The address and the tab title.** The screens are drawn at whatever
  address the person opened, and the tab title comes from the route, not
  from this file.
- **Everything outside this file.** The chat, the sidebar, the admin area,
  and "Log out" in the two account menus.

### Why none of it can change

The edits are text inside elements and one string prop: `title`, which
`Screen` prints as the text of its `<h1>`. The tree React builds for each
screen is the same before and after, element for element: the same types,
the same classes, the same `onClick` on the same button. The one handler
that is written in place, `() => window.location.assign(loginUrl())` on the
"Log in" button, is the same source text in both versions. No element gains
or loses a parent, a key or a type. `UserGate` has no state and no effect of
its own; it reads `useUser()` and returns one of six trees, and which one is
decided by `status`, which this change does not touch.

One JSX expression does go away: the `{" "}` at the end of the old line 83.
It was never an element. It was there because the English approval sentence
is split over two source lines, and JSX drops a line break between text and
an expression, so the space before the app name had to be written out. The
Korean sentence is on one source line. The space before `{APP_TITLE}` is in
the middle of that line, and JSX keeps a space there by itself. In the "not
logged in" sentence `{APP_TITLE}` now comes first on its line, with "를"
straight after it; nothing has to be written out there either. Both rendered
sentences were checked: "Data Agent" and "를" touch, and there is one space
where there should be one.

Nothing looks the old text up. A search of the repo finds these strings as
text on a screen, in comments and in documents, and nowhere in logic: no
test, no script and no comparison reads them.

The server never renders these screens. `UserProvider` starts in `loading`
on the server and in the browser alike, so the server sends the spinner and
the four screens only ever exist in the browser. Changing their text cannot
make the two disagree.

---

## 3. Summary of edits

| Step | File | Current lines | Screen | Lines whose text changes |
|---|---|---|---|---|
| 1a | `src/components/user-gate.tsx` | 50-58 | on the way to the login page | 54 |
| 1b | `src/components/user-gate.tsx` | 60-77 | not logged in | 62, 64, 70, 73 |
| 1c | `src/components/user-gate.tsx` | 79-95 | waiting for approval | 81, 83-84, 88, 91 |
| 1d | `src/components/user-gate.tsx` | 97-106 | login check failed | 98, 100, 103 |

No import changes. No new file. No `className` changes. `src/app/layout.tsx`,
`src/lib/app-title.ts`, `src/components/ui/button.tsx`,
`src/providers/user-provider.tsx` and `src/lib/auth-client.ts` are not
touched.

Steps 1a and 1b do not move any line. Step 1c removes one line, so step 1d
is at lines 96-105 once 1c is done. The file ends at 106 lines.

---

## 4. Step 1: `src/components/user-gate.tsx`

Each step replaces one block whole. Inside a block only the text changes;
every other line is the same in the old and the new block, so pasting the
new block over the old one is the whole step.

### 1a. Lines 50-58: on the way to the login page

**Current code:**

```tsx
  if (status === "redirecting") {
    return (
      <div className="flex min-h-screen items-center justify-center p-4">
        <p className="text-sm text-muted-foreground">
          Going to Samsung SSO...
        </p>
      </div>
    );
  }
```

**Replace with:**

```tsx
  if (status === "redirecting") {
    return (
      <div className="flex min-h-screen items-center justify-center p-4">
        <p className="text-sm text-muted-foreground">
          Samsung SSO로 이동 중...
        </p>
      </div>
    );
  }
```

| Line | Old | New |
|---|---|---|
| 54 | `Going to Samsung SSO...` | `Samsung SSO로 이동 중...` |

The three dots stay three plain full stops, as they are now.

### 1b. Lines 60-77: not logged in

**Current code:**

```tsx
  if (status === "signed-out") {
    return (
      <Screen title="You are not logged in">
        <p className="text-sm text-muted-foreground">
          Log in with Samsung SSO to use {APP_TITLE}.
        </p>
        <Button
          className="w-full"
          onClick={() => window.location.assign(loginUrl())}
        >
          Log in
        </Button>
        <Button variant="ghost" className="w-full" onClick={checkAgain}>
          Check again
        </Button>
      </Screen>
    );
  }
```

**Replace with:**

```tsx
  if (status === "signed-out") {
    return (
      <Screen title="로그인되어 있지 않습니다">
        <p className="text-sm text-muted-foreground">
          {APP_TITLE}를 사용하려면 Samsung SSO로 로그인하세요.
        </p>
        <Button
          className="w-full"
          onClick={() => window.location.assign(loginUrl())}
        >
          로그인
        </Button>
        <Button variant="ghost" className="w-full" onClick={checkAgain}>
          다시 확인
        </Button>
      </Screen>
    );
  }
```

| Line | Old | New |
|---|---|---|
| 62 | `<Screen title="You are not logged in">` | `<Screen title="로그인되어 있지 않습니다">` |
| 64 | `Log in with Samsung SSO to use {APP_TITLE}.` | `{APP_TITLE}를 사용하려면 Samsung SSO로 로그인하세요.` |
| 70 | `Log in` | `로그인` |
| 73 | `Check again` | `다시 확인` |

`{APP_TITLE}` moves from the end of the sentence to its start. Write "를"
straight after the closing brace, with no space between them. Do not type
"Data Agent" in its place.

### 1c. Lines 79-95: waiting for approval

**Current code:**

```tsx
  if (status === "pending") {
    return (
      <Screen title="Waiting for approval">
        <p className="text-sm text-muted-foreground">
          An administrator has to approve your account before you can use{" "}
          {APP_TITLE}.
        </p>
        <p className="text-sm font-medium">{userId}</p>
        <Button className="w-full" onClick={checkAgain}>
          Check again
        </Button>
        <Button variant="ghost" className="w-full" onClick={logout}>
          Log out
        </Button>
      </Screen>
    );
  }
```

**Replace with:**

```tsx
  if (status === "pending") {
    return (
      <Screen title="승인 대기 중">
        <p className="text-sm text-muted-foreground">
          관리자가 계정을 승인해야 {APP_TITLE}를 사용할 수 있습니다.
        </p>
        <p className="text-sm font-medium">{userId}</p>
        <Button className="w-full" onClick={checkAgain}>
          다시 확인
        </Button>
        <Button variant="ghost" className="w-full" onClick={logout}>
          로그아웃
        </Button>
      </Screen>
    );
  }
```

| Old line | Old | New line | New |
|---|---|---|---|
| 81 | `<Screen title="Waiting for approval">` | 81 | `<Screen title="승인 대기 중">` |
| 83-84 | `An administrator has to approve your account before you can use{" "}` and `{APP_TITLE}.` | 83 | `관리자가 계정을 승인해야 {APP_TITLE}를 사용할 수 있습니다.` |
| 88 | `Check again` | 87 | `다시 확인` |
| 91 | `Log out` | 90 | `로그아웃` |

This is the one block that gets shorter: two source lines become one, and
the `{" "}` goes with the line break it was there for. If the `{" "}` is
left at the end of the Korean line, nothing breaks, but there is then a
stray space after the full stop. Keep `{APP_TITLE}`, with one space before
the opening brace and "를" straight after the closing one.

### 1d. Lines 97-106 (96-105 after 1c): login check failed

This is the last `return` of the function, not an `if` block. The closing
brace of the function on the line after it stays.

**Current code:**

```tsx
  return (
    <Screen title="Could not check your login">
      <p className="text-sm text-muted-foreground">
        The login service or the server did not answer.
      </p>
      <Button className="w-full" onClick={checkAgain}>
        Try again
      </Button>
    </Screen>
  );
```

**Replace with:**

```tsx
  return (
    <Screen title="로그인 상태를 확인하지 못했습니다">
      <p className="text-sm text-muted-foreground">
        로그인 서비스 또는 서버가 응답하지 않았습니다.
      </p>
      <Button className="w-full" onClick={checkAgain}>
        다시 시도
      </Button>
    </Screen>
  );
```

| Line now | Line after 1c | Old | New |
|---|---|---|---|
| 98 | 97 | `<Screen title="Could not check your login">` | `<Screen title="로그인 상태를 확인하지 못했습니다">` |
| 100 | 99 | `The login service or the server did not answer.` | `로그인 서비스 또는 서버가 응답하지 않았습니다.` |
| 103 | 102 | `Try again` | `다시 시도` |

### After the four steps

Doing it by hand instead of pasting the blocks, these are the things to get
right:

- **"Check again" is in the file twice,** on lines 73 and 88, and both
  become "다시 확인".
- **`{APP_TITLE}` is in two sentences,** on lines 64 and 83, and stays in
  both.
- **Line 44 is not part of this.** `aria-label="Checking your login"` on the
  spinner stays as it is.

The file is plain ASCII today. After the edit it holds Korean and has to be
saved as UTF-8, which is what the editor does by default and what the files
that already hold Korean are (`src/components/chat/chat-view.tsx`, the
greeting on line 669).

---

## 5. Design notes

- **Why the text is written into the file.** The app has no translation
  layer; the greeting on the chat page is a Korean string in the component.
  Korean only was the choice, so these screens are done the same way, and
  the change stays at twelve strings in one file.
- **Why `{APP_TITLE}` stays in the sentences.** The English sentences take
  the app name from `APP_TITLE`, and so does every tab title. Keeping it
  means the screens still follow `NEXT_PUBLIC_APP_TITLE`.
- **Why "를" and not "을".** The particle follows the last sound of the name.
  "Data Agent" is read 에이전트, which ends in a vowel, so it is "를". If
  `NEXT_PUBLIC_APP_TITLE` is ever set to a name that ends in a consonant
  sound, this one character has to become "을", on lines 64 and 83.
- **Why "Samsung SSO" stays in Latin letters.** It is the name of the
  service, and it is how the login page the person lands on names itself.
- **Why there are two labels for one function.** "다시 확인" and "다시 시도"
  both run `checkAgain`, as "Check again" and "Try again" do today. The
  first sits where a second look may find a different answer (approved by
  now, logged in by now); the second sits where the check itself failed.
  The Korean keeps the distinction the English makes.
- **Why each block is replaced whole.** "Check again" occurs twice, under
  `<Button>` lines that look alike. A block that starts at its own `if
  (status === ...)` cannot be put in the wrong place.
- **Why each Korean sentence is one source line.** The longest is 68 columns
  wide counting a Korean letter as two, so they fit, and for the approval
  sentence one line is what lets the `{" "}` go.
- **Why nothing is done about the font.** The Korean letters on the chat
  page already come from the machine's Korean font. These screens now do the
  same. Loading a Korean web font is a separate decision for the whole app.

---

## 6. Not part of this change

- **The spinner's label.** `aria-label="Checking your login"` on line 44 is
  not shown on screen; a screen reader reads it. It was not on the list.
  After this change it is the only English left in what this file renders.
- **"Log out" in the account menus.** `src/components/chat/session-sidebar.tsx`
  line 609 and `src/components/admin/admin-sidebar.tsx` line 308 stay in
  English.
- **Keeping Korean words whole when a line wraps.** The class `break-keep`
  makes a narrow window break a line between words. It would go on the three
  sentence paragraphs (`className="text-sm text-muted-foreground
  break-keep"`, lines 63, 82 and 99 as the file is now) and, for the titles,
  on the `<h1>` in `Screen` (line 20). Measured for the approval sentence, with the rule that
  class stands for (`word-break: keep-all`) set by script: it reads "…사용할
  수 / 있습니다." at 390px, 375px and 360px, changes nothing while the
  sentence fits on one line, and the block keeps the same height when it
  does not. It is a class, not text, so it is left out.
- **The admin area.** `src/components/admin/overview-view.tsx` line 143 has a
  heading "Waiting for approval" and `src/components/admin/parts.tsx` has its
  own "Try again". Those are the admins' screens, not these.
- **The page language.** `<html lang="en">` in `src/app/layout.tsx` stays.
  A screen reader may read the Korean with an English voice, as it already
  may for the greeting.
- **Text about these screens elsewhere.** `STRUCTURE.md` quotes the English
  text in its table of states (lines 232-236) and on lines 262-263 and
  285-286. `DEPLOY.md` line 31 and `.env.example` line 44 quote "Could not
  check your login". Comments in `src/providers/user-provider.tsx` (lines
  64, 192 and 294) and `src/lib/auth-client.ts` (line 24) name the buttons
  "Check again", "Try again" and "Log in". None of these was edited; they
  describe the same screens and buttons under their old labels.
- **A language switch.** Showing Korean or English by the browser's language
  was the other option and was not chosen.

---

## 7. How to verify

Type-check first; it must be clean:

```
npx tsc --noEmit -p tsconfig.json
```

Then confirm the edits are the ones listed and nothing else:

```
git diff --stat -- src
```

should name one file, `src/components/user-gate.tsx`, with 12 insertions and
13 deletions.

```
git diff -U0 -- src/components/user-gate.tsx | grep "^[-+]"
```

Apart from the two file headers it must print the thirteen old lines (54,
62, 64, 70, 73, 81, 83, 84, 88, 91, 98, 100, 103) and the twelve new ones
from the tables in section 4, and nothing else.

```
grep -n "Going to\|not logged in\|Log in\|Check again\|Waiting for\|An administrator\|Log out\|Could not\|did not answer\|Try again" src/components/user-gate.tsx
```

should print nothing, and

```
grep -n "Checking your login" src/components/user-gate.tsx
```

should print one line, 44.

The screens need the login stand-in, and the approval screen needs a login
that is neither approved nor an admin. Locally, with the two stand-ins (see
"Trying the admin area locally" in `STRUCTURE.md`), start the fake backend
with both switches off:

```
# PowerShell
$env:FAKE_IS_ADMIN = "0"; $env:FAKE_IS_ACTIVE = "0"; node dev/fake-backend.mjs

# Git Bash
FAKE_IS_ADMIN=0 FAKE_IS_ACTIVE=0 node dev/fake-backend.mjs
```

Both are needed: an admin counts as approved. On a real backend any account
no admin has activated will do. Then open the app in a window at least 420px
wide:

1. **Waiting for approval.** After the spinner the screen reads, top to
   bottom: "승인 대기 중", "관리자가 계정을 승인해야 Data Agent를 사용할 수
   있습니다.", the login ID, "다시 확인", "로그아웃". The sentence is on one
   line, with one space before "Data Agent", none between "Data Agent" and
   "를", and nothing after the full stop.
2. **Its size.** In the browser's inspector the box with `max-w-sm` is 384px
   wide and 204px high, and each button is 36px high and as wide as the box.
3. **Both themes.** These screens have no theme switch of their own; change
   the system's light/dark setting, or pick a theme in the chat first.
   Light: a blue "다시 확인" with white text on a pale page. Dark: a
   near-white "다시 확인" with dark text on a near-black page. "로그아웃" has
   no fill in either and gets a grey one under the pointer.
4. **Keyboard.** Press Tab until "다시 확인" has the focus ring, then once
   more: the ring moves to "로그아웃". Enter on "다시 확인" does what a
   click does in step 5.
5. **"다시 확인", still waiting.** Click it. The spinner shows for a moment
   and the same screen comes back.
6. **"로그아웃", and the "not logged in" screen.** Click "로그아웃". The
   browser leaves the app for `/auth/logout`. Open the app's address again
   in the same tab. It does not log in by itself and reads: "로그인되어 있지
   않습니다", "Data Agent를 사용하려면 Samsung SSO로 로그인하세요.",
   "로그인", "다시 확인". In the inspector the box is 384px wide and 168px
   high.
7. **"다시 확인", not logged in.** Click it. The spinner shows for a moment
   and the same screen comes back, without a trip to the login page.
8. **"로그인".** Click it. The browser goes to the login page and comes
   back logged in, onto the approval screen of step 1.
9. **On the way to the login page.** Log out as in step 6, then type the
   app's address into a new, empty tab (not a duplicate of this one). After
   the spinner one grey line, "Samsung SSO로 이동 중...", shows in the
   middle of the page until the login page answers, and the tab ends on the
   approval screen. Locally the line is there for a moment only; slowing
   the network down in the browser's developer tools gives time to read it.
10. **"다시 확인", approved.** On the approval screen, approve the account:
    on a real backend from `/admin` with an admin account; locally stop the
    fake backend and start it again with `FAKE_IS_ACTIVE` set to `1`. Click
    "다시 확인". The chat opens, without a page reload, on the greeting.
11. **Login check failed.** Stop the login stand-in and reload. The screen
    reads: "로그인 상태를 확인하지 못했습니다", "로그인 서비스 또는 서버가
    응답하지 않았습니다.", "다시 시도". In the inspector the box is 384px
    wide and 116px high.
12. **"다시 시도".** Click it with the stand-in still stopped: the spinner,
    then the same screen. Start the stand-in again and click once more: the
    spinner, then the app goes on from where step 10 left it.
13. **A narrow window.** On the approval screen, drag the window down to
    about 360px. The sentence takes two lines, the buttons fill the width,
    and there is no horizontal scrollbar. The line may end inside a word;
    that is the behaviour described in section 2, and section 6 has the
    change for it.
14. **The spinner's label.** In the inspector, during a reload, the spinning
    icon still carries `aria-label="Checking your login"`.
15. **Approval taken away.** If an admin account is at hand: open the chat
    as an approved person who is not an admin, and deactivate that account
    from `/admin` in another browser. Within a few seconds the chat is
    replaced by the Korean approval screen.
