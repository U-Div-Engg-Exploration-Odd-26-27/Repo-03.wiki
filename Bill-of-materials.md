<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>3D Printer Electronics BOM</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@500;700&display=swap">
<style>
:root {
  --bg: #f4f5f7;
  --card: #ffffff;
  --ink: #15202b;
  --muted: #5d6b7a;
  --line: #d9dee5;
  --head: #e8ecf1;
  --copper: #a8541c;
  --hl: #fbeadb;
  --font-body: "Inter", system-ui, -apple-system, "Segoe UI", sans-serif;
  --font-num: "JetBrains Mono", ui-monospace, Menlo, Consolas, monospace;
}
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #0f1419; --card: #161d25; --ink: #e8edf2; --muted: #93a1b0;
    --line: #2a3541; --head: #1d2733; --copper: #e39a5f; --hl: #2a2119;
    color-scheme: dark;
  }
}
* { box-sizing: border-box; }
body {
  margin: 0;
  background: var(--bg);
  color: var(--ink);
  font-family: var(--font-body);
  font-size: 15px;
  line-height: 1.55;
  padding: 32px 16px 48px;
}
main { max-width: 980px; margin: 0 auto; display: flex; flex-direction: column; gap: 24px; }
header { display: flex; flex-direction: column; gap: 10px; }
h1 { font-size: clamp(1.6rem, 4.2vw, 2.1rem); line-height: 1.15; margin: 0; letter-spacing: -0.015em; text-wrap: balance; }
h2 { font-size: 1.1rem; margin: 0; }
.chips { display: flex; flex-wrap: wrap; gap: 8px; margin: 4px 0 0; padding: 0; list-style: none; }
.chips li {
  background: var(--card); border: 1px solid var(--line); border-radius: 999px;
  padding: 3px 12px; font-size: 0.84rem; color: var(--muted); white-space: nowrap;
}
section { display: flex; flex-direction: column; gap: 10px; min-width: 0; }
.wrap { overflow-x: auto; background: var(--card); border: 1px solid var(--line); border-radius: 10px; }
table { border-collapse: collapse; width: 100%; min-width: 760px; table-layout: fixed; }
th, td { padding: 12px 14px; text-align: left; vertical-align: top; border-bottom: 1px solid var(--line); }
thead th { background: var(--head); font-size: 0.78rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.06em; color: var(--muted); vertical-align: bottom; }
tbody tr:last-child td { border-bottom: 0; }
td.n { color: var(--muted); font-family: var(--font-num); }
td.part { font-weight: 600; }
td.qty, th.qty { text-align: center; white-space: nowrap; }
td.qty { font-family: var(--font-num); }
td.qty small { display: block; font-family: var(--font-body); font-weight: 400; color: var(--muted); font-size: 0.76rem; }
td.notes { color: var(--muted); }
td.num, th.num { text-align: right; white-space: nowrap; font-family: var(--font-num); font-variant-numeric: tabular-nums; }
thead th.num { font-family: var(--font-body); }
tr.hl td { background: