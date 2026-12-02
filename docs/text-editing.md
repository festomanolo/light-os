# Light OS — Text Editing

## nano (beginner-friendly)

```bash
nano filename.txt
```

Key shortcuts:
- `Ctrl+O` → Save
- `Ctrl+X` → Exit
- `Ctrl+K` → Cut line
- `Ctrl+U` → Paste
- `Ctrl+W` → Search
- `Ctrl+\` → Search and replace

## vi / vim

```bash
vi filename.txt
```

Modes:
- Normal mode (default): navigation and commands
- Insert mode: `i` to enter, `Esc` to exit
- Command mode: `:` to enter

Common commands:
```
i          Insert before cursor
a          Insert after cursor
Esc        Return to normal mode
:w         Save
:q         Quit
:wq        Save and quit
:q!        Quit without saving
dd         Delete line
yy         Yank (copy) line
p          Paste
/pattern   Search forward
n          Next match
:%s/old/new/g    Replace all occurrences
```

## sed (stream editing)

```bash
# Replace first occurrence on each line
sed 's/foo/bar/' file.txt

# Replace all occurrences
sed 's/foo/bar/g' file.txt

# In-place edit
sed -i 's/foo/bar/g' file.txt

# Delete lines matching a pattern
sed '/^#/d' file.txt    # delete comment lines

# Print specific lines
sed -n '5,10p' file.txt
```

## awk (pattern scanning)

```bash
# Print specific column (space-delimited)
awk '{print $2}' file.txt

# Print lines matching a pattern
awk '/error/ {print}' logfile.txt

# Sum a column
awk '{sum += $3} END {print sum}' data.txt

# CSV processing
awk -F, '{print $1, $3}' data.csv
```

## diff and patch

```bash
# Compare two files
diff original.txt modified.txt

# Create a patch
diff -u original.txt modified.txt > changes.patch

# Apply a patch
patch original.txt < changes.patch
```
