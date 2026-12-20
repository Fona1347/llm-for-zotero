# Chat switching with answer highlights

Windows, Zotero 10.0.11, isolated test profiles, headless Gecko at 1440 × 960. All conversations are synthetic. Compare [upstream 1419ce62](https://github.com/yilewang/llm-for-zotero/commit/1419ce62c9817300a48f20faffadf71718236d11) and [PR 0724fe3b](https://github.com/Fona1347/llm-for-zotero/commit/0724fe3bddbd4164edde3b143810c1a86b8d8836).

## Results in milliseconds

| Turns | Tab | Build | Show p50 | Show p90 | Settle p50 | Jump p50 | Marks after jump |
| ---: | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 40 | open | main | 71 | 128 | 133.5 | 319 | 0 |
| 40 | open | PR, unmarked | 62 | 119 | 122 | 389 | 0 |
| 40 | open | PR, one marked answer in five | 62.5 | 118 | 133.5 | 346 | 8 |
| 40 | paper | main | 97 | 136 | 160.5 | 397 | 0 |
| 40 | paper | PR, unmarked | 102.5 | 208 | 168 | 401 | 0 |
| 40 | paper | PR, one marked answer in five | 98 | 125 | 158 | 375 | 8 |
| 120 | open | main | 57.5 | 75 | 117 | 1319 | 0 |
| 120 | open | PR, unmarked | 58.5 | 117 | 128 | 1252 | 0 |
| 120 | open | PR, one marked answer in five | 57 | 72 | 118 | 1285 | 24 |
| 120 | paper | main | 92 | 112 | 153.5 | 1145 | 0 |
| 120 | paper | PR, unmarked | 99 | 163 | 161 | 1114 | 0 |
| 120 | paper | PR, one marked answer in five | 98.5 | 155 | 178 | 1195 | 24 |

The fixture calls the Library tab open and the Paper tab paper. **Show** measures the time from a history click to the first frame where the selected chat and its newest answer are present. **Settle** measures time to the last observed DOM mutation or the answer appearing, whichever came later. The subsequent 300 ms quiet interval is excluded. These timings cover the reader's initial view. They do not include model generation or a network sync.

**Jump** separately times the synchronous click on the first turn in the navigator, forcing the rest of the conversation into the DOM (80 or 240 messages). It excludes the subsequent scroll and paint. This is a heavier workload with only three samples per row.

## Method

1. Start from the [standalone switch test on main](https://github.com/yilewang/llm-for-zotero/blob/1419ce62c9817300a48f20faffadf71718236d11/test-isolated/perf/standaloneSwitch/standaloneSwitchTiming.workflow.test.ts). Apply [this small patch](626-standalone.patch) on a disposable checkout. It adds Windows path handling, an optional highlight fixture, a jump timer and assertions on rendered marks. Use the same instrumented test on both builds.
2. Run the opt-in standalone switch fixture in a disposable test profile with LLM_FOR_ZOTERO_STANDALONE_SWITCH_BENCH=1. The runner must point to the test directory only. Use MOZ_HEADLESS=1, MOZ_HEADLESS_WIDTH=1440 and MOZ_HEADLESS_HEIGHT=960. Set BENCHMARK_626_MARKS=0 on main (B) and the unmarked PR (U), and 1 for the marked PR (M).
3. Switch six times between two prepared chats per tab and length. The answers include inline and display math, a table, code, a link and repeated prose. In M the phrase “The model is” is marked in every fifth answer, including the last one. A synthetic start offset of zero exercises the unique-text fallback after the heading. The test checks that marks appear on each switch and counts them after the jump.
4. Rotate launch order across three rounds (B U M, M B U, U M B). Pool the 18 switches per row for the median and nearest-rank 90th percentile. The three jump timings per row are summarised by their median. [Raw samples in launch order](626-samples.json) include frame gaps and DOM counts. Larger frame gaps can include scheduling delays.

Results are specific to this Windows host. Small differences are sensitive to scheduling and garbage collection.

## Repeating the run on Windows

Use a disposable checkout for each revision, Node 24 and the test dependencies from the repository. Set `ZOTERO_PLUGIN_ZOTERO_BIN_PATH` to the test executable in a new PowerShell session. Leave profile, data-directory and snapshot overrides unset. Run with the test profile only. The fixture seeds and resets chats.

Save the [instrumentation patch](626-standalone.patch) beside the checkout, then run the following inside it. Choose 0 for the two unmarked builds or 1 for the marked PR. Copy the result aside between runs.

```powershell
git apply --check ../626-standalone.patch
git apply ../626-standalone.patch
$env:ZOTERO_PLUGIN_KILL_COMMAND = 'echo isolated-only'
$env:MOZ_NO_REMOTE = '1'
$env:MOZ_HEADLESS = '1'
$env:MOZ_HEADLESS_WIDTH = '1440'
$env:MOZ_HEADLESS_HEIGHT = '960'
$env:NODE_ENV = 'test'
$env:LLM_FOR_ZOTERO_WORKFLOW_TESTS = '1'
$env:LLM_FOR_ZOTERO_TEST_ENTRIES = 'test-isolated/perf/standaloneSwitch'
$env:LLM_FOR_ZOTERO_TEST_HTTP_PORT = '38726'
$env:LLM_FOR_ZOTERO_STANDALONE_SWITCH_BENCH = '1'
$env:BENCHMARK_626_MARKS = '0'
& '.\node_modules\.bin\zotero-plugin.cmd' test --no-watch
```

Both cases should pass. The result is `.scaffold/test/data/standalone-switch-timing.json`. For the measurements here, the same patched file was staged under a temporary test entries directory, with an English test profile. The raw samples above include only the timing and count fields used for comparison.

