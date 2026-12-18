# Day 3: Profile before you change

What I built: ...

What it printed: ...

What I learned: ...

![output](output_day3.png)

> How: open Day 3 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day3.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- Count the rows read
- Spot the full scan
- Find the real slow part

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-web-l10` then `git pull`. Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-web-l10.git` (first time only), then `%cd cbc-internship-web-l10` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p tools day-03` (it is fine if it is already there).
3. Make the file `tools/reads.js`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== tools/reads.js =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `tools/reads.js`. Colab: start a new cell with the line `%%writefile tools/reads.js`, paste the script under it and run the cell.
4. Make the file `day-03/find_slow.js`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== day-03/find_slow.js =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `day-03/find_slow.js`. Colab: start a new cell with the line `%%writefile day-03/find_slow.js`, paste the script under it and run the cell.
5. Run it from the repo folder: `node day-03/find_slow.js`. Colab: `!node day-03/find_slow.js`.
6. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day3.png`.
7. Open your Level 10 repo in VS Code or GitHub Codespaces and pull the latest files (`git pull`).
8. Add tools/reads.js from today's task (it counts how many stored rows one call reads).
9. Guess first: write your guess in project/PERF_PLAN.md, then run the script.
10. When you run it, node day-03/find_slow.js.
11. Finish `day-03/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day3.png` and add the line `![output](output_day3.png)`.
12. Save it on GitHub: `git add .` then `git commit -m "Day 3: Profile before you change"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
13. Open https://github.com/<your-username>/cbc-internship-web-l10/tree/main/day-03 and check your files are there. Copy that address, paste it in the Day 3 box below and press Send. Day 4 opens at once.
14. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-web-l10` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Count how many stored rows /api/stats and search by label read.

## Run
```
node day-03/find_slow.js
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
