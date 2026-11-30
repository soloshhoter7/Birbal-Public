# Birbal: how the numbers were measured

Every number in the README comes from a command below, run on **26 Nov 2026** against the private repository
(branch `BRB-114_goals_and_habits`, working tree including uncommitted work). No estimates. Commands are shown as run
from the repository root unless noted; outputs are copied verbatim.

## Lines of code (non-blank lines, tracked + untracked-not-ignored files)

No `cloc` on the machine, so lines were counted with `git ls-files` and `grep -cv '^\s*$'`. Virtual environments,
`node_modules`, Pods and build output are ignored by `.gitignore` and so not counted.

```bash
files() { { git ls-files; git ls-files --others --exclude-standard; } | sort -u | grep -E "\.($1)\$" \
  | while read f; do [ -f "$f" ] && echo "$f"; done; }
for L in "py:Python" "java:Java" "tsx|ts:TypeScript" "swift:Swift" "kt:Kotlin" "js:JavaScript" "sh:Shell" "html:HTML"; do
  ext=${L%%:*}; name=${L##*:}
  n=$(files "$ext" | wc -l | tr -d ' ')
  loc=$(files "$ext" | tr '\n' '\0' | xargs -0 cat | grep -cv '^[[:space:]]*$')
  echo "$name files=$n nonblank_lines=$loc"
done
```

```
Python files=492 nonblank_lines=114874
Java files=489 nonblank_lines=65941
TypeScript files=161 nonblank_lines=19804
Swift files=46 nonblank_lines=12661
Kotlin files=2 nonblank_lines=102
JavaScript files=2 nonblank_lines=106
Shell files=5 nonblank_lines=159
HTML files=10 nonblank_lines=1045
```

Total of the four main languages (Python + Java + TypeScript + Swift): **213,280** non-blank lines; all eight listed:
**214,692**. (These include test code, which is a large share; see below.)

## Workflows and skills

```bash
cd SoundAgent
venv311/bin/python -I -c "
import sys; sys.path.insert(0,'.')
from workflows.registry import WORKFLOWS
print('registered_workflows', len(WORKFLOWS))
pre={}
for k in WORKFLOWS: pre[k.split('.')[0]]=pre.get(k.split('.')[0],0)+1
print(sorted(pre.items(), key=lambda x:-x[1]))"
ls workflows/skills/*.py | grep -v __init__ | wc -l
ls workflows/actions/*.py | grep -v __init__ | wc -l
```

```
registered_workflows 47
[('mac', 11), ('grocery', 4), ('career', 4), ('tickets', 4), ('ride', 3), ('price', 3), ('signin', 2), ('food', 2),
 ('email', 2), ('docs', 2), ('workspace', 1), ('message', 1), ('security', 1), ('linkedin', 1), ('interests', 1),
 ('commute', 1), ('chats', 1), ('media', 1), ('flight', 1), ('lab', 1)]
23
54
```

- **47** registered workflows (46 production + 1 lab), in 20 areas.
- **23** shared skill modules (`workflows/skills/`: flowkit, sign-in, sign-in brain, Hand, payments, OTP, passwords, …).
- **54** action modules (`workflows/actions/`).

## Tests

```bash
echo py_test_files $(ls SoundAgent/resources/tests/test_*.py | wc -l)
echo py_test_methods $(grep -hE '^\s+(async )?def test_' SoundAgent/resources/tests/test_*.py | wc -l)
echo java_test_files $(find Application/birbal-server/src/test -name '*Test.java' | wc -l)
echo java_test_methods $(grep -rhE '@(Test|ParameterizedTest)\b' --include='*.java' Application/birbal-server/src/test | wc -l)
```

```
py_test_files 182
py_test_methods 2542
java_test_files 154
java_test_methods 1004
```

**3,546** test methods in **336** test files (Python agent + Java server). Counted, not run: both suites include tests
that call a paid model, so they were not executed for this page.

## Sites signed in

```bash
cd SoundAgent
python3 -I -c "
import json,collections;d=json.load(open('memory/signin_seen.json'))
print(collections.Counter(v['state'] for v in d.values())); print({k:v['state'] for k,v in d.items()})
r=json.load(open('memory/signin_routes.json')); print('routes', len(r), sorted(r.keys()))"
```

```
Counter({'signed_in': 13})
{'amazon': 'signed_in', 'blinkit': 'signed_in', 'bookmyshow': 'signed_in', 'cleartrip': 'signed_in',
 'district': 'signed_in', 'eatclub': 'signed_in', 'flipkart': 'signed_in', 'google': 'signed_in',
 'linkedin': 'signed_in', 'rapido': 'signed_in', 'swiggy': 'signed_in', 'uber': 'signed_in', 'whatsapp': 'signed_in'}
routes 16 ['127.0.0.1', 'amazon.in', 'bigbasket.com', 'blinkit.com', 'bookmyshow.com', 'cleartrip.com', 'district.in',
 'eatclub.in', 'flipkart.com', 'makemytrip.com', 'myntra.com', 'practice.test', 'rapido.bike', 'swiggy.com',
 'uber.com', 'zepto.com']
```

- **13** sites currently signed in.
- **14** real sites with a learnt sign-in route (16 entries minus the two local practice hosts `127.0.0.1` and
  `practice.test`).

## Daily test suite and reliability

Read-only queries on the server's SQLite database (`Application/birbal-server/data/birbal.db`):

```bash
cd Application/birbal-server
sqlite3 "file:data/birbal.db?mode=ro" "select count(*), min(day), max(day) from suite_runs where by_test=0 or by_test is null;
  select count(*) from suite_cases;"
sqlite3 "file:data/birbal.db?mode=ro" "select id, day, reliability_before from suite_runs order by id asc limit 3;"
sqlite3 "file:data/birbal.db?mode=ro" "select report_json from suite_runs order by id desc limit 1" \
  | python3 -I -c "import json,sys; d=json.load(sys.stdin); print(d['reliabilityBefore'], d['reliabilityAfter'], d['counts'])"
sqlite3 "file:data/birbal.db?mode=ro" "select status, count(*) from suite_cases group by status order by 2 desc;
  select count(distinct site) from suite_cases; select count(distinct workflow_id) from suite_cases;"
```

```
47|2026-10-29|2026-11-25
277
1|2026-10-29|0.669858033469568
2|2026-10-30|0.669565652855608
3|2026-10-31|0.661251952082103
0.723147366662784 0.7334442393321355 {'passed': 11, 'rescued': 1, 'failed': 2, 'no_answer': 0, 'stopped': 1, 'skipped': 0}
passed|144
skipped|58
failed|55
stopped|15
rescued|5
20
14
```

- **47** daily suite runs from 29 Oct to 25 Nov 2026; **277** live cases across **20** sites and **14** workflows.
- Reliability: **67.0%** before the first run (29 Oct) → **73.3%** after the latest run (25 Nov).
- Case outcomes: 144 passed, 5 rescued by the walker, 55 failed, 15 stopped, 58 skipped.
- Formula (`SuiteReliability.java`): each run scores 1 (done), 0.75 (done after the walker took over), 1 (not
  available, reported plainly) or 0 (failed); per task R = (Σ wᵢ·sᵢ + 2·0.5) / (Σ wᵢ + 2) with wᵢ = 0.5^(age/7 days);
  overall = mean of tasks weighted by how often the owner starts each.

## Privacy score

```bash
grep -h "privacy: score" ~/Library/Logs/Birbal/server.log | tail -1
```

```
... com.birbal.server.PrivacyScore : privacy: score 86; not yet: [browser-keychain, history-clean]
```

**86 / 100** (computed by the server; goal ≥ 90; two items open).

## Commits

```bash
git log --oneline | wc -l
git log --reverse --format='%ad' --date=short | head -1
git log -1 --format='%ad' --date=short
```

```
208
2026-08-19
2026-11-19
```

**208** commits between 19 Aug and 19 Nov 2026 (later work is still uncommitted and is included in the line counts).

## App screens

```bash
ls Application/birbal-app/app/ "Application/birbal-app/app/(tabs)"
```

```bash
ls Application/birbal-app/app/ | grep -v -e "^_layout.tsx$" -e "^(tabs)$" | wc -l
# 46
```

8 tab screens (`activity, ask, goals, index, journal, stats, tasks, today`) and 46 further routes in
`app/` (files and folders, excluding `_layout.tsx` and `(tabs)`).

## Privacy test set

```bash
python3 -I -c "import json;d=json.load(open('Application/birbal-server/src/test/resources/privacy-cases.json'));print('privacy cases',len(d))"
```

```
privacy cases 300
```

Counted, not run (the live variant calls the local model and is slow; results are not quoted in the README).

## Screenshots

Taken on 26 Nov 2026 from the iOS Simulator (iPhone 17 Pro, iOS 26.5) running the owner's Release build against
the live local server, status bar overridden to 9:41. Each image was checked by eye before keeping it:

- `02-today.png`: the morning-digest item (a named brokerage newsletter) is blurred.
- The Website sign-ins header (shows an e-mail address) and the Settings page (owner name and personal sections)
  were captured but not kept.
- The owner's first name remains in `03-ask-action-plan.png` (greeting) and `06-privacy-center.png` (Mac device name).
- Suite case values are randomized test inputs and public places; "Home" is a label, not an address.
- Mac app screenshots were not taken: screen access to the Mac app was declined.
- Images were downscaled to 603×1311.
