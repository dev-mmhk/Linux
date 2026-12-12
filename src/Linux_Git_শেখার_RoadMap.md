# Linux + Git শেখার যাত্রা

এটি আমার Linux ও Git শেখার রোডম্যাপ ও অগ্রগতির খাতা। প্রতিটি ধাপ শেষ হলে `[ ]` কে `[x]` করে দেব।

> Git-এর সব কমান্ড এক জায়গায় দেখতে: [Git সম্পূর্ণ চিটশিট](Git%20সম্পূর্ণ%20চিটশিট.md)

## আমার পরিবেশ

| বিষয় | অবস্থা |
|---|---|
| অপারেটিং সিস্টেম | Windows |
| টার্মিনাল | Git Bash |
| WSL (Ubuntu) | নেটওয়ার্কের কারণে ইনস্টল আটকে ছিল, পরে আবার চেষ্টা করব |
| GitHub ইউজারনেম | `dev-mmhk` |
| GitHub সংযোগ | SSH key দিয়ে |

## অগ্রগতি এক নজরে

| ধাপ | বিষয় | অবস্থা |
|---|---|---|
| ১ | Linux বেসিক কমান্ড | সম্পন্ন |
| ২ | Git মূল চক্র | সম্পন্ন |
| ৩ | Branch ও Merge | সম্পন্ন |
| ৪ | GitHub ও SSH | সম্পন্ন |
| ৫ | ভুল ঠিক করা ও Conflict | সম্পন্ন |
| ৬ | `.gitignore`, Clone, Stash, Tag | সম্পন্ন |
| ৭ | Fork ও Pull Request | সম্পন্ন |
| ৮ | Linux-এর গভীরে | চলবে |
| ৯ | Shell script | বাকি |
| ১০ | WSL ও Ubuntu | বাকি |
| ১১ | বাস্তব প্রজেক্ট | বাকি |
| ১২ | Git-এর উচ্চতর বিষয় | পরে |

---

## ধাপ ১: Linux বেসিক কমান্ড (সম্পন্ন)

- [x] `pwd`, `ls`, `ls -la`
- [x] `cd`, `cd ..`
- [x] `mkdir`, `touch`
- [x] `cat`, `echo`, `>` ও `>>`
- [x] `cp`, `mv`, `rm`
- [x] `nano` দিয়ে ফাইল এডিট
- [x] `Tab` অটো-কমপ্লিট ও `↑` দিয়ে আগের কমান্ড

## ধাপ ২: Git মূল চক্র (সম্পন্ন)

- [x] Git ইনস্টল ও `user.name`, `user.email` সেটআপ
- [x] `git init`
- [x] `git status`
- [x] `git add` ও `git commit`
- [x] `git log` ও `git log --oneline`
- [x] `git diff`
- [x] Working Directory → Staging Area → Repository ধারণা

## ধাপ ৩: Branch ও Merge (সম্পন্ন)

- [x] `git branch`, `git switch -c`, `git switch`
- [x] `git merge`
- [x] `git branch -d`
- [x] `git log --oneline --graph --all`

## ধাপ ৪: GitHub ও SSH (সম্পন্ন)

- [x] GitHub অ্যাকাউন্ট ও রিপোজিটরি
- [x] `git remote add`, `git push`, `git pull`
- [x] SSH key বানানো (`ssh-keygen -t ed25519`)
- [x] public key GitHub-এ যোগ করা
- [x] `ssh -T git@github.com` দিয়ে সংযোগ যাচাই
- [x] `git remote set-url` দিয়ে SSH লিংকে বদলানো
- [x] লগইন ছাড়া `git push`

## ধাপ ৫: ভুল ঠিক করা ও Conflict (সম্পন্ন)

- [x] `git restore` ও `git restore --staged`
- [x] `git commit --amend`
- [x] `git revert`
- [x] `git reset --soft` ও `--hard`
- [x] ইচ্ছা করে merge conflict বানিয়ে সমাধান
- [x] `git merge --abort`

## ধাপ ৬: `.gitignore`, Clone, Stash, Tag (সম্পন্ন)

- [x] `.gitignore` ও `git rm --cached`
- [x] `git clone`, `git fetch`, `git pull`-এর পার্থক্য
- [x] `git stash`, `git stash pop`
- [x] `git tag` ও `git push origin --tags`

## ধাপ ৭: Fork ও Pull Request (সম্পন্ন)

- [x] Fork, Clone, `upstream` যোগ করা
- [x] আলাদা branch-এ কাজ করে নিজের fork-এ push
- [x] Pull Request খোলা

> এখানে পৌঁছে Git-এর প্রায় ৯০% দৈনন্দিন কাজ আমার জানা হয়ে গেছে।

---

## ধাপ ৮: Linux-এর গভীরে (এখন এখানে)

**লক্ষ্য:** টার্মিনালে মাউস ছাড়া আত্মবিশ্বাসের সাথে কাজ করা।

### ফাইল ও পারমিশন

- [ ] `ls -l` আউটপুট পড়তে পারা (`rwxr-xr-x` মানে কী)
- [ ] `chmod` (সংখ্যা ও অক্ষর দুই পদ্ধতিতেই)
- [ ] `chown` ও `whoami`
- [ ] `rm -r`, `cp -r`, `mkdir -p`

### ফাইল পড়া ও খোঁজা

- [ ] `head`, `tail`, `tail -f`
- [ ] `less`, `wc`
- [ ] `grep` (`-i`, `-r`, `-n`)
- [ ] `find` (নাম, ধরন, আকার দিয়ে)

### Pipe ও Redirect

- [ ] pipe `|` দিয়ে কমান্ড জোড়া লাগানো, যেমন `ls -la | grep txt`
- [ ] `>`, `>>`, `2>` (error আলাদা ফাইলে)
- [ ] `sort`, `uniq`, `cut`

### প্রসেস ও সিস্টেম

- [ ] `ps`, `top`, `kill`
- [ ] `df -h`, `du -sh`
- [ ] `history`, `which`, `man`

### প্যাকেজ ও পরিবেশ (WSL/Ubuntu-তে)

- [ ] `sudo`, `apt update`, `apt install`
- [ ] `export`, `$PATH`
- [ ] `~/.bashrc` এডিট করা, `alias` বানানো

**অনুশীলন:**

1. একটা ফোল্ডারের সব `.txt` ফাইলে একটা শব্দ খুঁজে বের করা (`grep -rn`)
2. `find` দিয়ে গত ৭ দিনে বদলানো ফাইলের তালিকা
3. `ls -la | grep ".md" | wc -l` দিয়ে `.md` ফাইল গোনা

## ধাপ ৯: Shell script

**লক্ষ্য:** বারবার করা কাজ অটোমেট করা।

- [ ] প্রথম script: `hello.sh` বানানো ও `chmod +x` দিয়ে চালানো
- [ ] ভ্যারিয়েবল ও `$1`, `$2` (আর্গুমেন্ট)
- [ ] `if` শর্ত
- [ ] `for` ও `while` লুপ
- [ ] ফাংশন
- [ ] `read` দিয়ে ইনপুট নেওয়া

**ছোট প্রজেক্ট আইডিয়া:**

1. ফোল্ডার ব্যাকআপ script (তারিখ সহ `.tar.gz` বানাবে)
2. `git-save.sh`: এক কমান্ডে `add`, `commit` ও `push`
3. ডাউনলোড ফোল্ডার গোছানোর script (ফাইলের ধরন অনুযায়ী আলাদা ফোল্ডারে)

## ধাপ ১০: WSL ও Ubuntu

**লক্ষ্য:** আসল Linux পরিবেশে কাজ করা।

- [ ] অন্য নেটওয়ার্কে (মোবাইল হটস্পট বা VPN) `wsl --install` আবার চেষ্টা
- [ ] না হলে `.msi` ম্যানুয়ালি ইনস্টল
- [ ] Ubuntu-তে username ও password সেট
- [ ] `sudo apt update && sudo apt upgrade`
- [ ] WSL-এ Git ও SSH key আবার সেটআপ
- [ ] ধাপ ১ থেকে ৭ দ্রুত আবার চালিয়ে দেখা

## ধাপ ১১: বাস্তব প্রজেক্ট

**লক্ষ্য:** শেখা জিনিস কাজে লাগিয়ে পোর্টফোলিও বানানো।

- [ ] একটা ছোট প্রজেক্ট (নোট অ্যাপ, ব্লগ বা পোর্টফোলিও পেজ) বানিয়ে GitHub-এ রাখা
- [ ] প্রতিটি পরিবর্তন আলাদা branch ও Pull Request দিয়ে করা
- [ ] ভালো `README.md` লেখা
- [ ] একটা shell script প্রজেক্টে যুক্ত করা
- [ ] ওপেন সোর্সে প্রথম Pull Request পাঠানো

**ওপেন সোর্সে শুরুর কৌশল:**

1. `good first issue` লেবেল খুঁজুন
2. `CONTRIBUTING.md` পড়ুন
3. বানান ভুল ঠিক, ডকুমেন্টেশন বা অনুবাদ দিয়ে শুরু করুন
4. এক PR-এ এক কাজ

## ধাপ ১২: Git-এর উচ্চতর বিষয় (পরে, দরকার হলে)

- [ ] `git reflog` (হারানো commit ফেরানো)
- [ ] `git rebase` ও `git rebase -i`
- [ ] `git cherry-pick`
- [ ] `git bisect`
- [ ] `git add -p`
- [ ] GitHub Actions (push করলে অটো টেস্ট)
- [ ] Branching strategy (GitHub Flow, Git Flow)

---

## সপ্তাহের অভ্যাস

| অভ্যাস | কেন |
|---|---|
| রোজ ২০–৩০ মিনিট টার্মিনালে কাটানো | কমান্ড হাতে বসে যায় |
| প্রতিটি কাজের পর commit | ইতিহাস পরিষ্কার থাকে |
| ভুল করলে আগে `git status` ও `git log` দেখা | কী ঘটছে বোঝা যায় |
| বিপজ্জনক কমান্ডের আগে থামা (`reset --hard`, `rm -r`, `push --force`) | কাজ হারানো এড়ানো যায় |
| সপ্তাহ শেষে এই ফাইলে অগ্রগতি আপডেট | নিজের উন্নতি চোখে দেখা যায় |

## নিরাপত্তার নিয়ম

1. পাসওয়ার্ড, API key ও private key (`id_ed25519`, `.pub` ছাড়া) কখনো commit বা শেয়ার করব না
2. push করা commit-এর ইতিহাস বদলাব না, `revert` ব্যবহার করব
3. `rm`, `reset --hard`, `clean -f` চালানোর আগে নিশ্চিত হব

## আটকে গেলে

1. error মেসেজটা পুরো পড়ব
2. `git status`, `git log --oneline --graph --all`, `ssh -vT git@github.com` চালিয়ে দেখব
3. `man <কমান্ড>` বা `git help <কমান্ড>` পড়ব
4. [Git চিটশিট](Git%20সম্পূর্ণ%20চিটশিট.md) খুলে মিলিয়ে নেব

## পরবর্তী লক্ষ্য

**ধাপ ৮ শেষ করে একটা shell script লেখা এবং সেটা GitHub-এ রাখা।**