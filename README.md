# practice1

A practice repository for learning the basic Git and GitHub workflow: cloning, committing and pushing.

## Overview

This repository is not an application. It was created to practise version-control basics, and it contains a single text file used as a sample change.

## Contents

| File | Description |
| --- | --- |
| [practice.txt](practice.txt) | Sample text file containing the word "hello". |
| [README.md](README.md) | This file. |

## Try it yourself

```bash
git clone https://github.com/suriyaprakash-25/practice1.git
cd practice1
echo "another line" >> practice.txt
git add practice.txt
git commit -m "Update practice file"
git push origin main
```

(Pushing requires write access to the repository; on a fork, push to your own copy.)

## Author

Built by [Suriyaprakash](https://github.com/suriyaprakash-25).
