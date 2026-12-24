# 維護決策

## 2026-09-11：建立 Windows-first 維護型 fork

**決定**：fork `voidful/hung-yi-lee-skill`，保留 MIT License 與完整歷史。本線預設分支用 `main`。本線聚焦繁中文件、Windows 開發 gate、Windows CI，以及逐筆審查的上游追蹤。

**理由**：`hung-yi-lee-skill` 是一套高品質的李宏毅老師 AI/機器學習課程知識庫、教學風格 DNA 與知識圖譜蒸餾 Skill。本 fork 補足 Windows 11 原生開發／驗收骨架、繁體中文維護入口，以及可審計的上游追蹤機制。

**限制**：

- 不把 fork 包裝成原創專案，不移除原作者 voidful、李宏毅老師與官方連結。
- 不發佈 PyPI 取代官方管道。
- 維護 gate 不預設安裝重型套件。
- 上游更新必須逐筆審查。

## 2026-09-11：依賴新鮮度追蹤

**決定**：`tools/check_dependency_freshness.py` 納管 `requirements-dev.txt` 與 `requirements.txt`。

**理由**：本 repo 的產品依賴（`youtube-transcript-api`, `networkx`, `python-louvain`, `yt-dlp`）與維護依賴（`pytest`, `ruff`）清單簡潔，納入每月新鮮度檢查以確保相容性。

## 2026-09-11：上游檢查涵蓋 Commit、PR 與 Issue 三面向

**決定**：`check_upstream_updates.py` 以 `--state all` 收集上游 PR 與 Issue，並追蹤 Commit SHA。`gh` 失敗時 fail closed（exit 2）。

**理由**：未合併即關閉的 PR 與待處理的 Issue 同樣可能揭露重要缺陷或需求。排程報告必須確保「未檢查」與「沒有新變更」截然分明。

## 2026-09-11：日常直接推 main

**決定**：日常維護修改在本機跑 `tools\dev_check.ps1` 後直接推 `origin/main`。Dependabot 與外部貢獻仍走 PR，合併前讀 diff。

**理由**：對齊 SanHsien 體系其他維護 fork 的治理規範。

## 2026-09-11：上游分支、PR 與 Issue 首次盤點結論

**決定**：
1. **上游分支**：僅 `upstream/main` 一個分支，無其他歷史或草稿分支。本 fork 唯一長期跟隨分支為 `upstream/main`。
2. **上游 PR（共 3 筆）**：
   - `#1` CLOSED：feat: add Hung-Yi Lee classic teaching style README（已由後續 commit 整合）。
   - `#2` MERGED：Fix requirements for a working fresh install（已合併進 main）。
   - `#3` MERGED：Fix CJK-collapsing concept node ids in the graph builder（已合併進 main）。
   - 當前無 open PR。
3. **上游 Issue（共 1 筆）**：
   - `#4` OPEN：「你真是个人才:)」，屬於社群正面回饋／留言，無代碼或架構改動需求，維持狀態。
4. **水位鎖定**：`tools/upstream_baseline.json` 鎖定 Commit `df5665d921a94c7937c27cf3c32e582008a95652`、PR 水位 `3`、Issue 水位 `4`。

**理由**：
- 確立乾淨的審查基準線，增量檢查未來僅需處理大於 `#4` 的新項目或 `df5665d` 之後的新 Commit。

## 2026-09-11：Windows 原生編碼免疫與零依賴繁簡通用支援

**決定**：
1. **Windows 原生編碼硬化**：在 `scripts/hungyi_kb.py` 中全量補齊所有檔案讀寫（`load_json`、`save_json`、`write_transcript_markdown`、`transcript_stats`、`write_markdown`、`append_log_entry`、`transcript_snippets`、`parse_transcript_lines`、`lint`）的 `encoding="utf-8"`，並在讀取時加入 `errors="replace"`；頂部加入標準 Windows `sys.stdout`/`sys.stderr` 的 UTF-8 自動 reconfigure。即使在完全未設 `PYTHONUTF8=1` 的舊版控制台或預設 CP950 環境下執行，也 100% 不崩潰。
2. **零外部依賴繁簡對齊（`scripts/hungyi_chinese.py`）**：以內建純字串與查表形式收錄 OpenCC 核心 4,012 個標準簡繁字元對照，並加入機器學習／人工智慧跨兩岸專業術語同義詞庫（如「神经网络」對齊「類神經網路」、「强化学习」對齊「增強式學習」）。搜尋（`search`）與知識圖譜查詢（`graph query`）自動進行雙向擴展，繁簡輸入皆能精準檢索。

**理由**：
- Windows 11 原生 PowerShell/CMD 預設採用系統代碼頁（如繁體中文版為 CP950），若缺乏 UTF-8 顯式宣告，讀取繁中 UTF-8 檔案或印出簡體字時直接擲出 `UnicodeDecodeError` / `UnicodeEncodeError`。
- 知識庫與逐字稿本體為繁體中文，使用者使用簡體字查詢時容易面臨完全無命中的困擾；採用內建零外部依賴設計可避免安裝繁重 C 擴充套件，維持極度輕量與高可靠度。

## 2026-09-11：全庫代碼審查與靜態分析硬化

**決定**：
1. **消除全庫 48 處 Ruff 警告**：
   - `scripts/hungyi_graph.py`：導入 `TYPE_CHECKING` 條件塊並引入 `import networkx as nx`，將原本使用字串註解 `"nx.Graph"` 改為直接使用 `nx.Graph`，解決動態導入導致模組級未定義變數問題；移除未使用之 `math` 與 `t2s` 導入；清理靜態字串之 `f-string` 宣告；優化字典純取值迭代（`PERF102`）。
   - `scripts/hungyi_chinese.py`：移除未使用的 `import re`。
   - `scripts/hungyi_kb.py`：將盲目捕獲所有例外的 `except Exception: pass` 縮窄為明確的 `(json.JSONDecodeError, OSError, KeyError)` 並加入 debug 警示；更新 `Iterable` 自 `collections.abc` 引入；明確補上 `subprocess.run(..., check=False)`；日誌時間戳補上 `tz=timezone.utc`；移除無 placeholder 的 `f-string` 與冗餘空字串 `print`。
   - `tools/tests/test_upstream_updates.py`：移除未使用的 `# noqa: I001`。
2. **擴充圖譜查詢單元測試**：在 `tools/tests/test_kb_helpers.py` 新增 `test_graph_query_and_token_matching`，針對繁體與簡體中文字詞在知識圖譜中的節點匹配邏輯提供自動化測試保障。

**理由**：
- 消除潛在的靜態分析隱患與未定義變數，確保 IDE、靜態分析器與運行時期行為高度一致。
- 遵循不盲目吞例外原則，在讀取持久化圖譜損毀時給出提示而非靜默失敗。

## 2026-09-12：檢索精度硬化、繁簡停用詞對齊與圖譜查詢優化

**決定**：
1. **停用詞庫繁簡對稱與中央化**：將原本散落在 `hungyi_kb.py` 的繁體停用詞移至 `scripts/hungyi_chinese.py:STOP_QUERY_TOKENS`，並擴充收錄簡體疑問詞（如「什么是」、「怎么」、「如何」、「为什么」等），提供 `is_stop_token()` 判斷函式，確保兩岸用語之停用詞過濾行為 100% 對稱。
2. **知識圖譜種子詞停用詞過濾**：在 `scripts/hungyi_graph.py:query_graph()` 中對查詢 token 進行 `is_stop_token()` 過濾，避免使用者以自然語言提問（如「什麼是Transformer」）時，「什麼是」被誤當成核心概念節點進行全圖 BFS 搜尋，造成無關節點稀釋檢索結果。
3. **消除同義詞逆向過度擴展（Over-expansion）缺陷**：修復 `expand_query_tokens()` 中 `cand in term` 的比對缺陷。原本的子字串比對會導致簡短通用詞（如「學習」）只要出現在任何專業術語複合詞中（如「對比學習」、「強化學習」、「聯邦學習」），就會一口氣被擴展成 28 種不相關的複合術語，造成檢索泛濫。移除 `cand in term` 後，僅保留 `term in cand`，維持複合名詞（如「深度學習架構」）正確帶出同義詞，同時保持通用詞純粹。
4. **知識圖譜 HTML 導出跳脫防護**：在 `scripts/hungyi_graph.py:export_html()` 中將社區標籤以 `html.escape()` 跳脫，避免自訂或特殊標籤造成 vis.js HTML 生成結構損壞或潛在 XSS 漏洞。
5. **BFS 佇列效能升級**：將 `query_graph()` 內的 BFS 探索佇列從 `list.pop(0)`（O(N) 時間複雜度）改為 `collections.deque.popleft()`（O(1) 時間複雜度）。
6. **測試覆蓋擴展**：在 `tools/tests/test_kb_helpers.py` 中新增繁簡停用詞對齊、同義詞不過度擴展、圖譜查詢停用詞過濾等 3 組單元測試，總測項自 42 項提升至 45 項。
7. **維護 CI 與測試依賴對齊**：將純 Python 依賴 `networkx>=3.4` 納入 `requirements-dev.txt`（附帶 `# freshness-hold: upstream compatibility floor`），同時在 `tools/tests/test_kb_helpers.py` 針對圖譜查詢測試配置 `pytest.importorskip("networkx")` 雙重防禦。徹底修復 CI 在未安裝產品全量依賴時跨 5 個 Python 版本（3.10-3.14）因 `ModuleNotFoundError: No module named 'networkx'` 報錯之問題。

**理由**：
- 提升自然語言輸入時李宏毅知識庫與知識圖譜查詢的準確度與穩健性，避免無效停用詞與過度泛化名詞破壞搜尋體驗。
- 確保維護 CI 工作流（Windows Python 3.10~3.14）與本機最小維護環境一致且 100% 綠燈通過。
- 遵循高標準程式碼品質與防禦性設計原則。



## 2026-10-25：上游巡檢無新項目、ruff 0.17 延後紀錄

**決定**：
1. 上游 `voidful/hung-yi-lee-skill` `main` 仍為 `df5665d`；PR 最高仍為 `#3`（`git ls-remote` 的 `refs/pull/*`），Issue 最高仍為 `#4`。無可引進項目，`reviewed_through` 與 PR／Issue 水位不變，只把 `reviewed_date` 推進到 2026-10-25。
2. `Dependency freshness` 紅燈來自 `ruff` 0.17.2 標為 REVIEW UPDATE。宣告 `ruff>=0.16` 本就允許 0.17.x，CI 實際裝的就是 0.17.2 且全綠；本機以 0.17.2 跑 gate（compileall、Ruff E9+F、pytest、連結檢查）亦全綠。依政策不調高下限，改在 `.github/dependency-deferrals.json` 記 `deferredLatest: 0.17.2`。

**觸發條件**：
- 上游 `main` 高於 `df5665d`，或出現編號 > `#4` 的 PR／Issue：依 `docs/UPSTREAM.md` 流程逐筆審查。
- PyPI 上 `ruff` 超過 0.17.2：延後自動失效，重新審視 release notes 並跑 gate。

## 2026-11-02：重審 Ruff 0.17.3，維持相容下限

**決定**：更新 `.github/dependency-deferrals.json` 的 Ruff `deferredLatest`，由 `0.17.2` 改為 `0.17.3`；`requirements-dev.txt` 的 `ruff>=0.16` 維持不變。

**理由與證據**：
- PyPI 查得 Ruff `0.17.3`，已超過既有延後版本；更新前 `python tools/check_dependency_freshness.py --strict` 為 exit 1，Ruff 顯示 `REVIEW UPDATE`。
- 已閱讀 [Ruff 0.17.3 release notes](https://github.com/astral-sh/ruff/releases/tag/0.17.3)：變更涉及 preview `shared-clock-mock`、`UP032` f-string 轉換修正、lexing／format 效能與文件，未列出本 repo 採用的 E9/F 規則變更。[PyPI 版本 metadata](https://pypi.org/pypi/ruff/0.17.3/json) 的 Python 要求為 `>=3.7`，涵蓋本 repo 的 Python 3.10–3.14 範圍；2026-11-02 實測僅涵蓋 3.14.10。
- 在 Windows 系統暫存目錄建立獨立 venv，以 PyPI 最新維護依賴 pytest `9.2.0`、Ruff `0.17.3`、networkx `3.7` 執行 `pwsh -NoProfile -File tools/dev_check.ps1`，exit 0；涵蓋 compileall、Ruff E9/F、91 個維護測試全數通過與 12 份文件連結檢查（0 斷鏈）。更新延後紀錄後，`python tools/check_dependency_freshness.py --strict` 為 exit 0，Ruff 顯示 `DEFERRED at 0.17.3`。
- 宣告本已允許 Ruff 0.17.3，不需要升高相容下限；此次延後的是提高宣告下限，並不阻擋安裝新版。

**重新審視條件**：PyPI Ruff 超過 `0.17.3` 時，依賴新鮮度檢查會再次提醒；沿用 patch 精度，不擴大延後範圍。

## 2026-11-22：SKILL.md 兩處 prompt 修正（prompt audit 第 3 批）

`SKILL.md` 與上游 `main` 相同（上游檔），本次為 fork 產品修正：

- **:36 過時引用**：寫「the 黑暗大陸 example used later in Technique 7」，但 Technique 7 的範例已換成魯夫／惡魔果實，黑暗大陸只剩 Avoid 那一行。改成「the 黑暗大陸 framing」，不再指向不存在的範例。
- **:595 壓力語言＋單一金範例**：「CRITICAL…you MUST review the examples」會讓模型照唯一金範例的長度與結構寫。保留讀範例這個動作，改為正常語氣並註明範例只是示意。

**重審條件**：上游改動這兩段時以上游為準，丟掉本修正；適合回貢上游，但需維護者在當次對話同意。

## 2026-12-25：同步上游 `df5665d..38261a8`（3 筆）

**決定**：全部採用，6 個衝突檔逐一處理，`reviewed_through` 推進到 `38261a80b51450703db3c316ca9ec5925cb7a5a3`。

| 檔案 | 處理 |
| --- | --- |
| `SKILL.md` | 採上游版。上游把 757 行精簡成 112 行的入口，細節移到 `references/`。本 fork 2026-11-22 的兩處修正隨之失效，依當時寫的條件丟掉 |
| `AGENTS.md` | 保留 fork 版，加入 `COURSE_TERMS` 與產品測試說明 |
| `scripts/hungyi_kb.py`、`hungyi_graph.py` | 兩邊合併：先用上游的 `COURSE_TERMS` 比對課程詞組，剩下的字詞照 fork 的停用詞與擴充規則處理；保留 fork 的 UTF-8 讀寫與錯誤訊息 |
| `README.md`、`README.en.md` | 採上游內容，保留 fork 維護連結與 Windows 安裝段 |
| 逐字稿、wiki、圖譜 | 照上游。語料由 27 份增加到 45 份逐字稿 |

**驗證**：上游新增的 4 項離線測試與 fork 91 項維護測試在裝有 networkx 的環境全過；`search` 與 `graph query` 實際執行，中文整句能對到「Harness Engineering」。
