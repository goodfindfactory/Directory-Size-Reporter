# Directory-Size-Reporter
A tiny, safe Python utility that prints human‑readable sizes for every file and folder inside a directory.
Directory Size Reporter

A lightweight Python utility that scans a directory, calculates its total size, and prints human‑readable sizes for every file and subfolder. Ideal for quick storage inspection, cleanup, and diagnostics on any system.

---

Features

• Recursive scanning of all subdirectories
• Readable size formatting (KB, MB, GB, TB)
• Cross‑platform support — Windows, macOS, Linux
• Uses only Python’s standard library
• Read‑only operation (no file modifications)


---

Usage

Run the script and enter the directory path you want to analyze:

python dirsize.py


Example output:

Directory size report for: /Users/example/Documents

Projects                      2.14 GB
Archive                       512.00 MB
notes.txt                     12.00 KB


---

Why Use It

Perfect for developers, archivists, retro collectors, and anyone who needs a fast, dependency‑free way to understand how storage is being used.