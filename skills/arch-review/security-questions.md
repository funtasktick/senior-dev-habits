# Eight security questions

A short list of the ways small software projects most often get hurt, written as questions a defender asks:
**is this protected, and what proves it?**

Each question links to the matching entry in MITRE ATT&CK®, a public catalogue of what real attackers do. The
wording here is our own. IDs were checked against ATT&CK v20 (October 2026); they can change between versions, so
follow the link rather than relying on the number.

## Ground rules for the review
- **Only the user's own project.** Read the code, configuration and history. Never test a live system, and never look at
  anyone else's.
- **Stop at the fix.** Say where the gap is, what could go wrong in plain words, and how to close it. Don't write
  attack code, example malicious input or break-in steps.
- **Never print a secret.** If you find a key or password, report the file, the line and what kind it is, not the value.
- **Don't install anything or change accounts without asking.** If a tool named here isn't installed, say so.
- **If a check is blocked or can't be done, report it as "not covered"** and move on. Don't reword the request to get
  around a safeguard.

## How to answer
Give every question one of these, with evidence (`file:line`, a setting, or a test):

| Answer | Meaning |
|---|---|
| **Protected** | Something concrete prevents it. Name it. "We're careful" doesn't count. |
| **Gap** | Nothing prevents it, or you found a hole. Give the smallest fix. |
| **Can't tell from the code** | It depends on a console or account setting. Say exactly what the user should look at. |
| **Doesn't apply** | Say why, in one line ("no server, no accounts"). |

Don't add the answers up into a score. A list like this can't prove a project is safe.

---

## 1. Could a package or tool we install be harmful?
**ATT&CK:** [T1195.001, Compromise Software Dependencies and Development Tools](https://attack.mitre.org/techniques/T1195/001/)

**What it looks like:** a library, plugin, editor extension or AI add-on turns out to be malicious, or a trusted one is
taken over. AI assistants can also suggest package names that don't exist, and someone may register that name.

**How to check:** list direct dependencies and what each is for. Is there a lock file (or exact versions, where the tool has no lock file), and is it committed? Look for
packages nobody uses, loose versions ("latest") and install scripts copied from the web.

**Check that keeps it closed:**
- Commit the lock file, and install from it in CI (`npm ci`, not `npm install`).
- Run a known-problems scan on every change (Dependabot, `npm audit`, `osv-scanner`).
- Before adding a package, confirm it exists, is maintained, and is the one you meant.

---

## 2. Could someone change what our build produces?
**ATT&CK:** [T1677, Poisoned Pipeline Execution](https://attack.mitre.org/techniques/T1677/)

**What it looks like:** the automatic build runs code from a stranger's pull request, or uses a third-party build step
that later changes. The code in the repo looks fine, but the released version isn't.

**How to check:** read the CI files. Which steps come from other people, and are they fixed to an exact version? Can a
pull request from outside reach secrets or the release step? Who can push to the main branch? If there's no CI, ask
which computer makes the release, who can use it, and whether the release is built from code that's been committed.

**Check that keeps it closed:**
- Pin third-party build steps to a full commit id, not a tag that can move.
- Give the build the fewest permissions it needs (in GitHub Actions, a `permissions:` block).
- Keep release secrets out of builds started by outside pull requests.
- Protect the main branch.

---

## 3. Could something our AI reads give it hidden instructions?
**ATT&CK:** [T1698, Indirect Prompt Injection](https://attack.mitre.org/techniques/T1698/)

**What it looks like:** a web page, issue, email, document or code comment contains text aimed at the AI instead of at
you. This matters in two places: the assistant you **build with**, and any AI feature **inside your product**.

**How to check:** what can the AI read that strangers can write? What can it do without asking: run commands, send
messages, spend money, see secrets? The danger is having both at once.

**Check that keeps it closed:**
- Keep approval switched on for actions that are hard to undo or that leave your computer.
- Read a skill, plugin or rules file before installing it, and review changes to `CLAUDE.md` and similar files like code.
- In your product: treat AI output as untrusted input, give the AI only the access the current user has, and enforce
  that in code, not in the prompt.

---

## 4. Are any keys or passwords lying around?
**ATT&CK:** [T1552, Unsecured Credentials](https://attack.mitre.org/techniques/T1552/)

**What it looks like:** an API key in the code, in an old commit, in a log, in a screenshot, or inside the released app.
Deleting it from the latest version doesn't remove it from the history.

**How to check:** search the current files **and** the git history, with a scanner that hides the values
(`gitleaks git --redact`). Check that secret files are in `.gitignore`. Check what logs and error reports contain.
Look at each hit before calling it a leak: a plain text search often matches harmless names. If no scanner is installed,
say the history is "not covered" rather than trusting a quick search.

**Check that keeps it closed:**
- A secret scan on every change, plus your code host's own secret scanning and push protection if it has them.
- Any key that was ever exposed is **replaced**, not just deleted.

---

## 5. Could someone get in through something we made public?
**ATT&CK:** [T1190, Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/)

**What it looks like:** a page, API or function reachable from the internet trusts what it's sent, or a test or admin
page was left open.

**How to check:** list everything reachable from outside. For each one: who may call it, where is that enforced on the
server, and is the input checked there?

**Check that keeps it closed:**
- For each entry point, a test that a signed-out user and the wrong user are both refused.
- Debug and admin pages are off in production, and a test proves it.
- ATT&CK describes what attackers do, not the coding mistakes that let them in. For those, use the
  [OWASP Top 10](https://owasp.org/www-project-top-ten/) (web) or [OWASP MASVS](https://mas.owasp.org/MASVS/) (mobile).

---

## 6. What could someone do with a stolen login?
**ATT&CK:** [T1078, Valid Accounts](https://attack.mitre.org/techniques/T1078/)

**What it looks like:** nobody "breaks in"; they sign in. It could be a user's account, or **yours**: code host, cloud,
app store, domain name, email.

**How to check:** in the product, how long does a login last, can it be ended, and do risky actions ask again? For the
project's own accounts, ask the user whether two-step sign-in is on. Look for shared or admin accounts used every day.

**Check that keeps it closed:**
- Two-step sign-in on every account that can release, deploy or delete. This is often the best ten minutes you'll spend.
- Tests that one user can't read or change another user's data.
- An alert or log entry for new admins, new keys and new sign-in methods.

---

## 7. Can strangers read our stored data, or change it?
**ATT&CK:** [T1530, Data from Cloud Storage](https://attack.mitre.org/techniques/T1530/) and
[T1565, Data Manipulation](https://attack.mitre.org/techniques/T1565/)

**What it looks like:** a storage bucket or database is open "just for testing". Or users can edit something that should be
fixed: a price, a score, a role, someone else's record.

**How to check:** for each place data is stored, who can read it and who can write it? Is that written in files in the
repo, or only set in a console? Which fields must users never change? Would you notice a quiet change?

**Check that keeps it closed:**
- Access rules kept in the repo and tested: signed out, another user, the owner.
- Backups kept somewhere the app itself can't delete, and a restore you've actually tried.

---

## 8. Could someone run up our bill?
**ATT&CK:** [T1496, Resource Hijacking](https://attack.mitre.org/techniques/T1496/)

**What it looks like:** someone uses your cloud account, your AI key or your email sending at your cost.

**How to check:** which paid services can a stranger trigger, directly or through your product? Is there a limit per
user? Is there a hard cap, or only an email after the money is spent?

**Check that keeps it closed:**
- Limits per user and per day on anything that costs money, enforced on the server.
- Maximum instances, spending caps where offered, and budget alerts.

---

## And for every gap: would we notice?
For each question, also ask: **if this happened last week, what would have told us?** A log line nobody reads doesn't
count. This is pattern 1 (silent failure) applied to security.

---

## Credit and licence
MITRE ATT&CK® and ATT&CK® are registered trademarks of The MITRE Corporation. This project isn't affiliated with or
endorsed by MITRE.

Technique names and IDs: © 2026 The MITRE Corporation. This work is reproduced and distributed with the permission of
The MITRE Corporation. MITRE's licence, from the
[ATT&CK Terms of Use](https://attack.mitre.org/resources/legal-and-branding/terms-of-use/):

> The MITRE Corporation (MITRE) hereby grants you a non-exclusive, royalty-free license to use ATT&CK® for research,
> development, and commercial purposes. Any copy you make for such purposes is authorized provided that you reproduce
> MITRE's copyright designation and this license in any such copy.

MITRE provides ATT&CK "as is", and says that using it doesn't guarantee full protection.
