# Day 7: Send less: gzip

What I built: ...

What it printed: ...

What I learned: ...

![output](output_day7.png)

> How: open Day 7 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day7.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- Big answers compressed
- Small ones stay plain
- Only when the browser asks

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-web-l10` then `git pull`. Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-web-l10.git` (first time only), then `%cd cbc-internship-web-l10` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p app day-07` (it is fine if it is already there).
3. Make the file `app/compress.js`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== app/compress.js =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `app/compress.js`. Colab: start a new cell with the line `%%writefile app/compress.js`, paste the script under it and run the cell.
4. Make the file `day-07/smaller.js`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== day-07/smaller.js =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `day-07/smaller.js`. Colab: start a new cell with the line `%%writefile day-07/smaller.js`, paste the script under it and run the cell.
5. Run it from the repo folder: `node day-07/smaller.js`. Colab: `!node day-07/smaller.js`.
6. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day7.png`.
7. Open your Level 10 repo in VS Code or GitHub Codespaces and pull the latest files (`git pull`).
8. Add app/compress.js from today's task.
9. When you run it, node day-07/smaller.js.
10. Finish `day-07/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day7.png` and add the line `![output](output_day7.png)`.
11. Save it on GitHub: `git add .` then `git commit -m "Day 7: Send less: gzip"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
12. Open https://github.com/<your-username>/cbc-internship-web-l10/tree/main/day-07 and check your files are there. Copy that address, paste it in the Day 7 box below and press Send. Day 8 opens at once.
13. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-web-l10` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Compress big answers and measure how many bytes you save.

## Run
```
node day-07/smaller.js
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
