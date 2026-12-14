# 已安裝技能清單（2026-12-14）

來源 repo（淺層複製於 ~/workspace/github-skills/，未執行任何安裝腳本）：
- https://github.com/anthropics/skills （Apache-2.0）
- https://github.com/gamedev-skills/awesome-gamedev-agent-skills （Apache-2.0）
- https://github.com/bergside/awesome-design-skills （MIT）
- https://github.com/modelcontextprotocol/servers （MIT/Apache-2.0 轉換中）
- https://github.com/punkpeye/awesome-mcp-servers （MIT，清單型 repo）

## 安裝到 ~/workspace/custom-skills/ 的技能（20 個，只取 SKILL.md）
文：anthropic-pdf、anthropic-docx、anthropic-pptx、anthropic-xlsx、anthropic-doc-coauthoring、anthropic-mcp-builder
設計：anthropic-frontend-design、anthropic-canvas-design、anthropic-theme-factory、design-clean、design-bold、design-neon、design-glassmorphism
武（遊戲）：gamedev-router、gamedev-game-feel、gamedev-level-design、gamedev-game-ui-ux、gamedev-create-game-assets、gamedev-rpg、gamedev-roguelike

觸發方式：直接跟布丁說需求即可（例如「幫我做簡報」「設計一個霓虹風頁面」「做一個 RPG 小遊戲」），布丁會搜尋並讀取對應 skill。

## MCP servers 評估（未安裝）
modelcontextprotocol/servers 內含 fetch、time、memory、sequentialthinking、filesystem、git、everything。
- fetch/time/memory/sequentialthinking：布丁已有等效內建工具，裝了是重複。
- filesystem/git：會給予廣泛檔案/版本庫存取，布丁已有受控的檔案與 GitHub connector，不另外開權限。
awesome-mcp-servers 是清單不是程式，保留在本地當目錄，之後想接特定服務再逐一評估安全接入。
