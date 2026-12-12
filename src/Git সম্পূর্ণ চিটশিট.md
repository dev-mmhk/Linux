# Git সম্পূর্ণ চিটশিট

শুরু থেকে Pull Request পর্যন্ত, সাথে পরে কাজে লাগার মতো উচ্চতর কমান্ড। `<...>` মানে নিজের মান বসাতে হবে।

## সূচিপত্র

- [শুরুর কথা: Git কী ও কেন লাগে](#শুরুর-কথা-git-কী-ও-কেন-লাগে)
- [১. মূল ধারণা](#১-মূল-ধারণা)
- [২. প্রাথমিক সেটআপ](#২-প্রাথমিক-সেটআপ)
- [৩. রিপোজিটরি শুরু](#৩-রিপোজিটরি-শুরু)
- [৪. দৈনন্দিন মূল চক্র](#৪-দৈনন্দিন-মূল-চক্র)
- [৫. পরিবর্তন ও ইতিহাস দেখা](#৫-পরিবর্তন-ও-ইতিহাস-দেখা)
- [৬. Branch](#৬-branch)
- [৭. Merge, Rebase ও Cherry-pick](#৭-merge-rebase-ও-cherry-pick)
- [৮. Remote ও GitHub](#৮-remote-ও-github)
- [৯. ভুল ঠিক করা](#৯-ভুল-ঠিক-করা)
- [১০. Stash](#১০-stash)
- [১১. Tag](#১১-tag)
- [১২. .gitignore](#১২-gitignore)
- [১৩. SSH key](#১৩-ssh-key)
- [১৪. খোঁজা ও ডিবাগ](#১৪-খোঁজা-ও-ডিবাগ)
- [১৫. দরকারি আরও কিছু](#১৫-দরকারি-আরও-কিছু)
- [১৬. প্রতিদিনের workflow](#১৬-প্রতিদিনের-workflow)
- [১৭. বিপদের সময় কী করবেন](#১৭-বিপদের-সময়-কী-করবেন)
- [১৮. তিন নিরাপত্তা নিয়ম](#১৮-তিন-নিরাপত্তা-নিয়ম)

---

## শুরুর কথা: Git কী ও কেন লাগে

Git হলো একটি **ভার্সন কন্ট্রোল সিস্টেম**: এটি প্রজেক্টের প্রতিটি পরিবর্তনের ইতিহাস মনে রাখে, আর চাইলে যেকোনো পুরোনো অবস্থায় ফেরা যায়। Linus Torvalds ২০০৫ সালে Linux কার্নেলের কাজ সামলাতে এটি বানান।

### Git আর GitHub এক জিনিস নয়

| | Git | GitHub |
|---|---|---|
| কী | আপনার পিসিতে চলা টুল | অনলাইনে Git রিপোজিটরি রাখার সেবা |
| কাজ | ইতিহাস রাখা, branch, merge | শেয়ার, টিমওয়ার্ক, Pull Request |
| ইন্টারনেট | লাগে না | লাগে |
| বিকল্প | নেই (এটাই মূল টুল) | GitLab, Bitbucket |

### Git ছাড়া কী ঝামেলা হয়

```
project_final.docx
project_final_v2.docx
project_final_v2_সত্যিই_শেষ.docx
project_final_v3_আসলেই_শেষ.docx
```

কোনটা সর্বশেষ, কোন ভার্সনে কী বদলেছে, দুজন একসাথে কাজ করলে কার পরিবর্তন কোথায় গেল, কিছুই বোঝা যায় না। **Git-এ থাকে একটাই ফোল্ডার, আর ইতিহাস তার ভেতরে সাজানো।**

### কেন লাগে

| সুবিধা | ব্যাখ্যা |
|---|---|
| **ইতিহাস ও পেছনে ফেরা** | কোড ভেঙে গেলে আগের কাজের অবস্থায় ফিরে যাওয়া যায় |
| **নিরাপদে পরীক্ষা** | নতুন ফিচার আলাদা branch-এ বানালে মূল কোডের ক্ষতি হয় না |
| **টিমে কাজ** | অনেকে একসাথে একই প্রজেক্টে কাজ করে পরে সহজে মেশাতে পারে |
| **ব্যাকআপ** | GitHub-এ push করলে কোড অনলাইনেও সুরক্ষিত থাকে |
| **দায়বদ্ধতা** | `git blame` দিয়ে জানা যায় কোন লাইন কে লিখেছে |
| **ওপেন সোর্স** | Fork ও Pull Request দিয়ে বিশ্বের যেকোনো প্রজেক্টে অবদান রাখা যায় |
| **চাকরির চাহিদা** | প্রায় সব ডেভেলপার চাকরিতে Git জানা ধরেই নেওয়া হয় |

### Git কীভাবে কাজ করে

**প্রতিটি commit প্রজেক্টের একটি স্ন্যাপশট।** Git এই স্ন্যাপশটের সারি জমিয়ে রাখে, আর আপনি যেকোনোটিতে ফিরে যেতে পারেন। ফাইল তিন জায়গার মধ্য দিয়ে যায়:

- **Working Directory** (যেখানে কাজ করেন)
- **Staging Area** (পরের সেভের জন্য বাছাই করা)
- **Repository** (সেভ করা ইতিহাস)

Git মূলত কোডের জন্য বানানো, তবে লেখালেখি, ডকুমেন্টেশন ও কনফিগ ফাইলেও কাজ করে। Word বা ছবির মতো বাইনারি ফাইলে পরিবর্তনের তুলনা তেমন সুবিধাজনক নয়।

---

## ১. মূল ধারণা

**Working Directory** → `git add` → **Staging Area** → `git commit` → **Local Repository** → `git push` → **Remote (GitHub)**

| শব্দ | মানে |
|---|---|
| Repository (repo) | প্রজেক্ট ও তার পুরো ইতিহাস (`.git` ফোল্ডারে থাকে) |
| Commit | ইতিহাসের একটা সেভ পয়েন্ট |
| Branch | সমান্তরাল কাজের আলাদা লাইন |
| HEAD | এখন যে commit/branch-এ আছেন তার নির্দেশক |
| origin | আপনার remote রিপো (সাধারণত নিজের GitHub রিপো বা fork) |
| upstream | fork করার মূল রিপো |
| Fork | অন্যের রিপোর নিজের অ্যাকাউন্টে কপি |
| Pull Request (PR) | "আমার পরিবর্তন মেশান" এই অনুরোধ |
| Tag | commit-এ স্থায়ী লেবেল, যেমন `v1.0` |
| Stash | অসমাপ্ত কাজ রাখার সাময়িক তাক |

---

## ২. প্রাথমিক সেটআপ

| কমান্ড | কাজ |
|---|---|
| `git --version` | Git-এর ভার্সন দেখায় |
| `git config --global user.name "নাম"` | নাম সেট করে |
| `git config --global user.email "ইমেইল"` | ইমেইল সেট করে |
| `git config --global init.defaultBranch main` | নতুন রিপোর ডিফল্ট branch `main` করে |
| `git config --global core.editor "nano"` | ডিফল্ট এডিটর বদলায় (Vim না চাইলে) |
| `git config --global alias.st status` | `git st` দিয়ে `git status` চালানোর শর্টকাট |
| `git config --list` | সব সেটিং দেখায় |
| `git help <কমান্ড>` | কমান্ডের ম্যানুয়াল খোলে |

---

## ৩. রিপোজিটরি শুরু

| কমান্ড | কাজ |
|---|---|
| `git init` | বর্তমান ফোল্ডারে নতুন রিপো শুরু করে |
| `git clone <URL>` | রিমোট রিপো পুরো ইতিহাস সহ নামায় |
| `git clone <URL> <ফোল্ডার>` | নির্দিষ্ট নামের ফোল্ডারে নামায় |
| `git clone --depth 1 <URL>` | শুধু সর্বশেষ অবস্থা নামায় (দ্রুত, হালকা) |

---

## ৪. দৈনন্দিন মূল চক্র

| কমান্ড | কাজ |
|---|---|
| `git status` | ফাইলের অবস্থা দেখায় |
| `git status -s` | সংক্ষিপ্ত অবস্থা |
| `git add <ফাইল>` | একটা ফাইল staging-এ রাখে |
| `git add .` | সব পরিবর্তন staging-এ রাখে |
| `git add -p` | পরিবর্তনের অংশ বেছে বেছে staging-এ রাখে |
| `git commit -m "মেসেজ"` | staged পরিবর্তন সেভ করে |
| `git commit -am "মেসেজ"` | ট্র্যাক করা ফাইলের add + commit একসাথে |
| `git commit --amend` | শেষ commit বদলায় (মেসেজ বা ফাইল যোগ) |
| `git commit --amend --no-edit` | মেসেজ না বদলে শেষ commit-এ ফাইল যোগ করে |
| `git rm <ফাইল>` | ফাইল মোছে ও মোছাটা staging-এ রাখে |
| `git rm --cached <ফাইল>` | ডিস্কে রেখে Git-এর ট্র্যাকিং থেকে সরায় |
| `git mv <পুরোনো> <নতুন>` | ফাইলের নাম বদলায় বা সরায় |

### ভালো commit মেসেজের নিয়ম

- ছোট ও পরিষ্কার লিখুন, যেমন "লগইন পেজে ভ্যালিডেশন যোগ"
- এক commit-এ এক কাজ
- "fix", "update", "asdf" এর মতো অস্পষ্ট মেসেজ এড়ান

---

## ৫. পরিবর্তন ও ইতিহাস দেখা

| কমান্ড | কাজ |
|---|---|
| `git diff` | staging-এ না রাখা পরিবর্তন দেখায় |
| `git diff --staged` | staged পরিবর্তন দেখায় |
| `git diff <branch1> <branch2>` | দুই branch-এর পার্থক্য |
| `git log` | পূর্ণ ইতিহাস |
| `git log --oneline` | প্রতি commit এক লাইনে |
| `git log --oneline --graph --all` | সব branch সহ গ্রাফ |
| `git log -n 5` | শেষ ৫টা commit |
| `git log --author="নাম"` | নির্দিষ্ট ব্যক্তির commit |
| `git log --since="2 weeks ago"` | সময় ধরে ফিল্টার |
| `git log -p <ফাইল>` | ফাইলের পরিবর্তনের ইতিহাস |
| `git log --grep="শব্দ"` | মেসেজে শব্দ খুঁজে commit বের করে |
| `git show <commit>` | একটা commit-এর বিস্তারিত |
| `git blame <ফাইল>` | প্রতি লাইন কে কবে লিখেছে |
| `git shortlog -sn` | কে কয়টা commit করেছে |

---

## ৬. Branch

| কমান্ড | কাজ |
|---|---|
| `git branch` | লোকাল branch-এর তালিকা |
| `git branch -a` | লোকাল ও রিমোট সব branch |
| `git branch -vv` | প্রতি branch-এর শেষ commit ও ট্র্যাকিং তথ্য |
| `git switch <নাম>` | branch-এ যায় |
| `git switch -c <নাম>` | নতুন branch বানিয়ে যায় |
| `git switch -` | আগের branch-এ ফিরে যায় |
| `git branch -m <নতুন-নাম>` | বর্তমান branch-এর নাম বদলায় |
| `git branch -M main` | জোর করে নাম `main` করে |
| `git branch -d <নাম>` | merge হওয়া branch মোছে |
| `git branch -D <নাম>` | merge না হলেও জোর করে মোছে ⚠️ |
| `git push origin --delete <নাম>` | রিমোট branch মোছে |
| `git checkout <নাম>` | পুরোনো পদ্ধতিতে branch বদল (`switch` প্রস্তাবিত) |

---

## ৭. Merge, Rebase ও Cherry-pick

| কমান্ড | কাজ |
|---|---|
| `git merge <branch>` | অন্য branch-এর কাজ বর্তমান branch-এ মেশায় |
| `git merge --no-ff <branch>` | সবসময় merge commit বানায় |
| `git merge --squash <branch>` | সব commit এক করে staging-এ আনে |
| `git merge --abort` | merge বাতিল করে |
| `git rebase <branch>` | বর্তমান branch-এর commit অন্য branch-এর মাথায় বসায় |
| `git rebase -i HEAD~3` | শেষ ৩ commit এডিট, একত্র বা সাজানো (interactive) |
| `git rebase --continue` | conflict মেটানোর পর rebase চালিয়ে যায় |
| `git rebase --abort` | rebase বাতিল করে |
| `git cherry-pick <commit>` | অন্য branch থেকে একটা commit নিয়ে আসে |

> ⚠️ **সোনালি নিয়ম:** যে commit আগেই push করে অন্যের সাথে শেয়ার করেছেন, সেগুলোতে `rebase` বা `reset` করবেন না।

### Merge Conflict সমাধান

conflict হলে ফাইলে এরকম দেখাবে:

```
<<<<<<< HEAD
বর্তমান branch-এর লেখা
=======
অন্য branch-এর লেখা
>>>>>>> branch-নাম
```

| ধাপ | কাজ |
|---|---|
| ১ | `git status` দিয়ে কোন ফাইলে conflict দেখুন |
| ২ | ফাইল খুলে `<<<<<<<`, `=======`, `>>>>>>>` মুছে সঠিক লেখা রাখুন |
| ৩ | `git add <ফাইল>` |
| ৪ | `git commit` (rebase হলে `git rebase --continue`) |
| বাতিল | `git merge --abort` বা `git rebase --abort` |

---

## ৮. Remote ও GitHub

| কমান্ড | কাজ |
|---|---|
| `git remote -v` | রিমোটের তালিকা ও URL |
| `git remote add origin <URL>` | রিমোট যোগ করে |
| `git remote set-url origin <URL>` | রিমোটের URL বদলায় (যেমন HTTPS থেকে SSH) |
| `git remote remove <নাম>` | রিমোট মোছে |
| `git push -u origin <branch>` | প্রথমবার push, সাথে ট্র্যাকিং ঠিক করে |
| `git push` | নতুন commit পাঠায় |
| `git push --force-with-lease` | নিরাপদ জোর করে push (rebase-এর পর) ⚠️ |
| `git fetch` | রিমোটের পরিবর্তন নামায়, মেশায় না |
| `git fetch --prune` | রিমোটে মুছে যাওয়া branch-এর রেফারেন্স পরিষ্কার করে |
| `git pull` | `fetch` + `merge` |
| `git pull --rebase` | `fetch` + `rebase` (পরিষ্কার ইতিহাসের জন্য) |

### Fork ও Pull Request প্রবাহ

| ধাপ | কাজ |
|---|---|
| ১ | GitHub-এ রিপো **Fork** করুন |
| ২ | `git clone git@github.com:আপনি/রিপো.git` |
| ৩ | `git remote add upstream <মূল-রিপোর-URL>` |
| ৪ | `git switch -c <নতুন-ফিচার>` |
| ৫ | কাজ করে `git add` ও `git commit` |
| ৬ | `git push -u origin <নতুন-ফিচার>` |
| ৭ | GitHub-এ **Compare & pull request** → বর্ণনা লিখে Create |
| আপডেট | রিভিউ অনুযায়ী বদলে আবার `git push` (PR নিজে আপডেট হয়) |

### Fork সিঙ্ক রাখা

```bash
git switch main
git fetch upstream
git merge upstream/main
git push origin main
```

---

## ৯. ভুল ঠিক করা

| পরিস্থিতি | কমান্ড |
|---|---|
| ফাইলের পরিবর্তন ফেলে দিতে চাই (স্থায়ী) ⚠️ | `git restore <ফাইল>` |
| ভুলে `add` করেছি | `git restore --staged <ফাইল>` |
| শেষ commit-এর মেসেজ ভুল | `git commit --amend -m "নতুন মেসেজ"` |
| শেষ commit-এ একটা ফাইল ভুলে গেছি | `git add <ফাইল>` তারপর `git commit --amend --no-edit` |
| push করা commit উল্টাতে চাই (নিরাপদ) | `git revert <commit>` |
| লোকাল commit বাতিল, পরিবর্তন staged থাকবে | `git reset --soft HEAD~1` |
| লোকাল commit বাতিল, পরিবর্তন ফাইলে থাকবে | `git reset --mixed HEAD~1` |
| লোকাল commit ও পরিবর্তন সব মুছতে চাই ⚠️ | `git reset --hard HEAD~1` |
| অ-ট্র্যাক করা ফাইল মুছতে চাই (আগে দেখে নিন) | `git clean -n` (পূর্বরূপ), তারপর `git clean -f` ⚠️ |
| পুরোনো কোনো ফাইলের সংস্করণ ফিরিয়ে আনতে চাই | `git restore --source=<commit> <ফাইল>` |
| ভুলে commit হারিয়ে ফেলেছি | `git reflog` তারপর `git reset --hard <কোড>` |

### তিন ধরনের reset

| ধরন | কী হয় |
|---|---|
| `--soft` | HEAD সরে, staging ও ফাইল অক্ষত |
| `--mixed` (ডিফল্ট) | HEAD সরে, staging খালি, ফাইল অক্ষত |
| `--hard` | HEAD, staging ও ফাইল সব পিছনে যায় |

### reflog: নিরাপত্তা জাল

```bash
git reflog                        # HEAD-এর সব নড়াচড়ার ইতিহাস
git reset --hard HEAD@{2}         # ২ ধাপ আগের অবস্থায় ফেরা
```

---

## ১০. Stash

| কমান্ড | কাজ |
|---|---|
| `git stash` | পরিবর্তন তাকে তুলে রাখে |
| `git stash -u` | নতুন (untracked) ফাইল সহ |
| `git stash push -m "বর্ণনা"` | নাম দিয়ে তুলে রাখে |
| `git stash list` | তাকে কী আছে |
| `git stash show -p` | সবচেয়ে ওপরের stash-এর বিবরণ |
| `git stash pop` | ফিরিয়ে আনে ও তাক থেকে সরায় |
| `git stash apply` | ফিরিয়ে আনে, তাকেও রাখে |
| `git stash drop` | ওপরের stash মোছে |
| `git stash clear` | সব stash মোছে ⚠️ |

---

## ১১. Tag

| কমান্ড | কাজ |
|---|---|
| `git tag` | সব tag দেখায় |
| `git tag v1.0` | হালকা tag বসায় |
| `git tag -a v1.0 -m "বর্ণনা"` | বর্ণনা সহ tag |
| `git tag -a v0.9 <commit>` | পুরোনো commit-এ tag |
| `git show v1.0` | tag-এর তথ্য |
| `git push origin v1.0` | একটা tag GitHub-এ পাঠায় |
| `git push origin --tags` | সব tag পাঠায় |
| `git tag -d v1.0` | লোকাল tag মোছে |
| `git push origin --delete v1.0` | রিমোট tag মোছে |

---

## ১২. .gitignore

| প্যাটার্ন | মানে |
|---|---|
| `secret.txt` | এই নামের ফাইল বাদ |
| `logs/` | পুরো ফোল্ডার বাদ |
| `*.log` | `.log` দিয়ে শেষ হওয়া সব ফাইল বাদ |
| `!important.log` | বাদের নিয়ম থেকে এই ফাইল ছাড় |
| `/build` | শুধু রুট ফোল্ডারের `build` বাদ |
| `node_modules/` | নির্ভরতার ফোল্ডার বাদ |
| `.env` | গোপন কনফিগ ফাইল বাদ |

আগেই commit হয়ে গেছে এমন ফাইল `.gitignore`-এ দিলেও ট্র্যাক হতে থাকে। ঠিক করতে:

```bash
git rm --cached <ফাইল>
git commit -m "ফাইলটা আর ট্র্যাক করছি না"
```

> ⚠️ পাসওয়ার্ড বা API key একবার commit হয়ে push হলে ফাঁস ধরে নিন। ফাইল মুছলেও ইতিহাসে থেকে যায়, তাই key বাতিল করে নতুন বানাতে হবে।

---

## ১৩. SSH key

| কমান্ড | কাজ |
|---|---|
| `ssh-keygen -t ed25519 -C "ইমেইল"` | নতুন key জোড়া বানায় |
| `ls -la ~/.ssh` | key ফাইল দেখায় |
| `cat ~/.ssh/id_ed25519.pub` | public key দেখায় (GitHub-এ পেস্ট করার জন্য) |
| `eval "$(ssh-agent -s)"` | agent চালু করে |
| `ssh-add ~/.ssh/id_ed25519` | key agent-এ লোড করে |
| `ssh-add -l` | agent-এ কোন key আছে |
| `ssh-keygen -lf ~/.ssh/id_ed25519.pub` | key-র fingerprint |
| `ssh -T git@github.com` | GitHub-এ সংযোগ পরীক্ষা |
| `ssh -vT git@github.com` | বিস্তারিত ডিবাগ সহ পরীক্ষা |

> 🔒 শুধু `.pub` ফাইলের লেখা শেয়ার করা যায়। `.pub` ছাড়া `id_ed25519` ফাইল (private key) কাউকে দেবেন না, কোথাও পেস্টও করবেন না।

port 22 ব্লক থাকলে `~/.ssh/config`-এ:

```
Host github.com
  Hostname ssh.github.com
  Port 443
  User git
```

---

## ১৪. খোঁজা ও ডিবাগ

| কমান্ড | কাজ |
|---|---|
| `git grep "শব্দ"` | ট্র্যাক করা ফাইলে শব্দ খোঁজে |
| `git log -S"শব্দ"` | যে commit-এ শব্দটা যোগ বা মোছা হয়েছে সেটা খোঁজে |
| `git blame <ফাইল>` | লাইন ধরে লেখকের তথ্য |
| `git bisect start` | বাগ কোন commit-এ ঢুকেছে বাইনারি সার্চে বের করার শুরু |
| `git bisect bad` / `git bisect good` | বর্তমান commit-কে খারাপ/ভালো চিহ্নিত |
| `git bisect reset` | bisect শেষ করে ফিরে আসে |

---

## ১৫. দরকারি আরও কিছু

| কমান্ড | কাজ |
|---|---|
| `git worktree add ../নতুন <branch>` | একই রিপোর আরেকটা ফোল্ডারে আরেক branch খোলে |
| `git submodule add <URL>` | অন্য রিপো সাব-ফোল্ডার হিসেবে যোগ করে |
| `git archive -o out.zip HEAD` | বর্তমান অবস্থার ZIP বানায় |
| `git diff --stat` | কোন ফাইলে কত লাইন বদলেছে |
| `git config --global pull.rebase true` | `git pull`-কে ডিফল্টে rebase করায় |

---

## ১৬. প্রতিদিনের workflow

```bash
git switch main
git pull                              # আগে নতুন কাজ নামান
git switch -c feature-নাম             # নতুন branch
# ... কাজ করুন ...
git status
git diff                              # কী বদলালো দেখুন
git add .
git commit -m "পরিষ্কার মেসেজ"
git push -u origin feature-নাম
# GitHub-এ Pull Request খুলুন
# merge হলে:
git switch main
git pull
git branch -d feature-নাম
```

---

## ১৭. বিপদের সময় কী করবেন

| সমস্যা | সমাধান |
|---|---|
| ভুল branch-এ commit করেছি | `git switch -c সঠিক-branch` (commit সাথে চলে আসে), তারপর পুরোনো branch-এ `git reset --hard HEAD~1` |
| সবকিছু এলোমেলো, কী হচ্ছে বুঝছি না | `git status`, `git log --oneline --graph --all`, `git reflog` |
| merge/rebase মাঝপথে আটকে | `git merge --abort` বা `git rebase --abort` |
| `rejected ... fetch first` | আগে `git pull`, তারপর `git push` |
| `Permission denied (publickey)` | `ssh-add -l`, না থাকলে `ssh-add ~/.ssh/id_ed25519` |
| `fatal: not a git repository` | ভুল ফোল্ডারে আছেন, `pwd` ও `ls -la` দেখুন |
| Vim-এ আটকে গেছি | `Esc`, তারপর `:wq` + Enter (সেভ) বা `:q!` (সেভ ছাড়া) |
| `detached HEAD` | `git switch -c নতুন-branch` দিয়ে কাজ বাঁচান, বা `git switch main` |

---

## ১৮. তিন নিরাপত্তা নিয়ম

1. `reset --hard`, `clean -f`, `push --force`, `branch -D` চালানোর আগে থামুন এবং নিশ্চিত হন
2. push করা commit-এ ইতিহাস বদলাবেন না (`rebase`, `reset`, `amend`), `revert` ব্যবহার করুন
3. পাসওয়ার্ড, API key, private key কখনো commit করবেন না