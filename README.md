# hello-git-course

A small collection of Python 3 scripts brought together while practicing Git. Merge commits in the history pull in work from three Tampere University course repositories on `course-gitlab.tuni.fi`:

- `git-course/basics-materials`
- `git-course/intermediate-normal-merge`
- `git-course/intermediate-merge-conflict`

The scripts use only the Python 3 standard library. Nothing in the tree declares extra packages.

## Contents

On the default branch, `master`:

| Path | Description |
| --- | --- |
| `hello_world.py` | Prints three lines of text. |
| `second.py` | Prints one line of text. |
| `basics/mergesort.py` | Reads comma-separated integers from standard input, sorts them with merge sort, and prints debug traces along the way. |
| `basics/readme.md` | Notes that `basics/` holds materials for the Basics repository exercises. |
| `ignore.txt` | A tracked text file added to test GitLab settings. |
| `.gitignore` | Ignores `*.in`, `*.out`, and `*.pyc`. |

The remote also has `release` and `feature/create-awesome`. Those branches keep the same `basics/` files, `.gitignore`, and `ignore.txt`. Their `hello_world.py` prints different lines, and they do not contain `second.py`.

## How to run

From the repository root, with Python 3:

```bash
python3 hello_world.py
```

```
Hello world!
Hello darkness my old friend
I've come to talk with you again
```

```bash
python3 second.py
```

```
Hello from another file
```

`basics/mergesort.py` waits for one line of integers separated by commas. Spaces around the commas are accepted.

```bash
python3 basics/mergesort.py
```

```
Enter numbers, separated by ',': 3,1,2
```

Before the result, the script prints the split strings, the parsed integers, and each split and merge. The last line is the sorted list:

```
[1, 2, 3]
```

The same program accepts that line on standard input:

```bash
printf '3,1,2\n' | python3 basics/mergesort.py
```

A token that is not an integer prints `Invalid input.` and the process exits with status 1.
