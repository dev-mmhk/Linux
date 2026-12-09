# Linux + Git চিটশিট

এ পর্যন্ত শেখা সব কমান্ড এক জায়গায়। Git Bash বা WSL-এ চালান।

## ১. Linux বেসিক

| কমান্ড | কাজ |
| --- | --- |
| `pwd` | এখন কোন ফোল্ডারে আছেন |
| `ls` | ফাইল/ফোল্ডারের তালিকা |
| `ls -la` | hidden ফাইল সহ বিস্তারিত তালিকা |
| `cd ফোল্ডার` | ফোল্ডারে ঢোকা |
| `cd ..` | এক ধাপ উপরে যাওয়া |
| `cd ~` | হোম ফোল্ডারে যাওয়া |
| `mkdir নাম` | নতুন ফোল্ডার বানানো |
| `touch ফাইল` | খালি ফাইল বানানো |
| `cat ফাইল` | ফাইলের লেখা দেখা |
| `cp a b` | কপি করা |
| `mv a b` | সরানো বা নাম বদলানো |
| `rm ফাইল` | ফাইল মোছা (ফেরত আসে না) |
| `rm -r ফোল্ডার` | ফোল্ডার সহ মোছা (সাবধান) |
| `nano ফাইল` | টার্মিনালে এডিট (সেভ: `Ctrl+O`, বের: `Ctrl+X`) |
| `clear` | স্ক্রিন পরিষ্কার |

### Redirect

| চিহ্ন | কাজ |
| --- | --- |
| `>` | ফাইলে নতুন করে লেখে (আগেরটা মুছে যায়) |
| `>>` | ফাইলের নিচে যোগ করে |

### কীবোর্ড শর্টকাট

| কী | কাজ |
| --- | --- |
| `Tab` | নাম অটো-কমপ্লিট |
| `↑` / `↓` | আগের/পরের কমান্ড |
| `Ctrl+C` | চলমান কমান্ড থামানো |
| `Ctrl+L` | স্ক্রিন পরিষ্কার |

## ২. Git সেটআপ

```bash
git --version
git config --global user.name "আপনার নাম"
git config --global user.email "you@example.com"
git config --list
```

## ৩. Git মূল চক্র

**Working Directory** → `git add` → **Staging Area** → `git commit` → **Repository**

| কমান্ড | কাজ |
| --- | --- |
| `git init` | নতুন রিপোজিটরি শুরু |
| `git status` | ফাইলের অবস্থা দেখা |
| `git add ফাইল` | staging-এ রাখা |
| `git add .` | সব পরিবর্তন staging-এ রাখা |
| `git commit -m "মেসেজ"` | commit করা |
| `git commit -am "মেসেজ"` | ট্র্যাক করা ফাইল add + commit একসাথে |
| `git diff` | কী বদলেছে দেখা |
| `git log` | পূর্ণ ইতিহাস |
| `git log --oneline` | প্রতি commit এক লাইনে |
| `git log --oneline --graph --all` | সব branch সহ ছবির মতো ইতিহাস |

## ৪. Branch ও Merge

| কমান্ড | কাজ |
| --- | --- |
| `git branch` | branch-এর তালিকা |
| `git switch -c নাম` | নতুন branch বানিয়ে সেখানে যাওয়া |
| `git switch নাম` | অন্য branch-এ যাওয়া |
| `git merge নাম` | অন্য branch-এর কাজ বর্তমান branch-এ মেশানো |
| `git branch -d নাম` | merge হওয়া branch মোছা |
| `git branch -M main` | বর্তমান branch-এর নাম `main` করা |
| `git merge --abort` | merge মাঝপথে বাতিল |

## ৫. GitHub

| কমান্ড | কাজ |
| --- | --- |
| `git remote add origin URL` | GitHub রিপোর সাথে সংযোগ |
| `git remote -v` | সংযোগ ঠিক আছে কিনা দেখা |
| `git push -u origin main` | প্রথমবার পাঠানো |
| `git push` | নতুন commit পাঠানো |
| `git pull` | GitHub থেকে নামানো |
| `git clone URL` | রিপোজিটরি কপি করে নামানো |

## ৬. ভুল ঠিক করা

| পরিস্থিতি | কমান্ড |
| --- | --- |
| ফাইলের পরিবর্তন ফেলে দিতে চাই (স্থায়ী) | `git restore ফাইল` |
| ভুলে `add` করেছি | `git restore --staged ফাইল` |
| শেষ commit-এর মেসেজ ভুল (push-এর আগে) | `git commit --amend -m "নতুন মেসেজ"` |
| push করা commit উল্টাতে চাই (নিরাপদ) | `git revert HEAD` |
| লোকাল commit বাতিল, পরিবর্তন staged থাকবে | `git reset --soft HEAD~1` |
| লোকাল commit ও পরিবর্তন দুটোই মুছতে চাই ⚠️ | `git reset --hard HEAD~1` |

**নিয়ম:** push করা commit-এ `reset` নয়, `revert` ব্যবহার করুন।

## ৭. Merge Conflict সমাধান

```
<<<<<<< HEAD
বর্তমান branch-এর লেখা
=======
অন্য branch-এর লেখা
>>>>>>> branch-নাম
```

| ধাপ | কাজ |
| --- | --- |
| ১ | ফাইল খুলে `<<<<<<<`, `=======`, `>>>>>>>` মুছুন |
| ২ | যে লেখা রাখতে চান সেটা রাখুন |
| ৩ | `git add ফাইল` |
| ৪ | `git commit -m "conflict সমাধান"` |

আটকে গেলে: `git merge --abort`

## ৮. Vim থেকে বের হওয়া

Git হঠাৎ Vim খুললে: `Esc` চাপুন, তারপর `:wq` লিখে Enter (সেভ করে বের), অথবা `:q!` (সেভ ছাড়া বের)।

## ৯. দৈনন্দিন Git workflow

```bash
git pull                      # আগে নতুন পরিবর্তন নামান
git switch -c feature-নাম     # নতুন branch
# ... কাজ করুন ...
git status
git add .
git commit -m "পরিষ্কার মেসেজ"
git push -u origin feature-নাম
```

## ১০. পরে যা শিখবেন

| বিষয় | কমান্ড |
| --- | --- |
| ফাইল উপেক্ষা করা | `.gitignore` |
| অসমাপ্ত কাজ সরিয়ে রাখা | `git stash`, `git stash pop` |
| ভার্সন চিহ্নিত করা | `git tag v1.0` |
| SSH দিয়ে লগইন | `ssh-keygen` |
| Linux permissions | `chmod`, `chown` |
| Pipe ও খোঁজা | `\|`, `grep`, `find` |
| ফাইল পড়া | `head`, `tail`, `less`, `wc` |
| Shell script | `.sh` ফাইল |
