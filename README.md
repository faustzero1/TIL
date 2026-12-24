# TIL

## 2026-12-08 
- I write this at 23:28 (UTC+7)
- Started learning German on Duolingo. Getting addicted; activated the 7-day Super trial today.
- Need to prepare for IELTS.
- Context switching: German feels fun, but IELTS is the priority (exam is closer, even if not that close).
- I've got to revive The Engine ASAP
- Tommorow: Wakeup at 03.45; 30 Push Ups; Wudhu; Tahajjud; Fajr at Masjid; 10k steps. 

## 2026-12-09 
- I need to optimize my circadian rythm
- Should I fix this "night owl" tho (?)
- Forcing myself hitting the sunlight in the morning could work to start the momentum engine earlier
- Warm light (yellow) are much more optimize for deep focus study / work than white "normal" light
- The time is ticking, it's getting closer and closer
- Armoured in Faith, Shield by Devotion, Armed with purity of Purpose. 

## 2026-12-10
### 11-point list for why you might feel “down”:
- Missing Fajar
- No Qur’an
- No dhikr
- No sunlight
- Bad sleep
- No walks
- Processed food
- Doom-scrolling on your phone
- Isolation from your loved ones
- Not keeping good company
- Zero purpose beyond this Dunya

## 2026-12-11
### Time anchoring & place anchoring
- Time anchoring: tie a task to a fixed point in the day, not to an hour count
- "Before Dzuhur" hits harder than "within 4 hours". 5 prayers = 5 built-in checkpoints every day
- Place anchoring: tie a mode to a place, so arriving there = switching on
- Gym = train. Masjid = reset. Café = solo focus.
- Bed should be for sleep only, no scrolling (?)
- Stack both: same place + same time = no willpower needed to start
- Formula: After [prayer], at [place], I do [one small task]
- e.g. After Ashar, at my desk: 1 TIL commit

## 2026-12-12
- If I can **Breath** I can **Think**
- If I can Think I can **Win**

## 2026-12-13
### From Repo to Reputation (webinar notes)
- Joined Webinar Series #147 "Programmer Ngonten" tonight
- The loop: need experience to get a job, need a job to get experience
- Public OSS contributions get noticed more. A merged PR means someone you can't fake reviewed your code
- Personal projects count, as long as I can defend the skill behind them in an interview
- A portfolio won't beat the ATS filter, but it works in front of a human. So meet more humans than filters
- Things like "Linux kernel" is endgame, not step one. Start with Alpine aports: my daily driver, real review, my niche
- Freelance 2019–2022 is real experience. Frame it, don't hide it
- Tomorrow: find 1 outdated package or newcomer issue in aports before Dzuhur

## 2026-12-14
### Certs: proof vs paper
- BNSP = proof of compliance, not skill. Good for gov/BUMN/tenders, but remote/global recruiters don't even read it
- Anthropic Academy teaches Claude stuff (AI fluency, API, Claude Code, MCP), not Linux/Bash/networking. My real fundamentals = HTB Academy + building CRC
- Google/IBM cyber certs: low weight for recruiters, but some can count as transfer credit later. So the value depends on where I use them (?)
- Cert freeze still ON. Shipped projects > badges

### LinkedIn hygiene
- Cert link: use the Credly URL (one click verify) + put the AWS validation number in Credential ID. 2 ways to verify
- Duolingo Score ≠ Duolingo English Test (DET), not the same thing. App mapping: 60-79 early B1, 100-114 early B2, 115-129 high B2
- My 60 was low because I wasn't grinding. Did the Jump here tests and it went to 121 in ~40 min
- Malay goes on LinkedIn at my real level. Overclaim 1 skill and recruiters start doubting the rest
- False friends ID vs MY (same word, different meaning): kereta = car, percuma = free, seronok = fun, budak = kid

### Git storage limits
- GitHub: warning at 50 MiB per file, hard block at 100 MiB, keep the repo under 1 GB
- Codeberg: 750 MiB of git storage per account, not per repo. Over quota = every push blocked, even history rewrites. Clean up before hitting it
- Simple rule: git for text, releases for binaries

## 2026-12-15
### ssh-agent without systemd
- Git kept asking my passphrase on every push. No agent was holding the key, and on Alpine + OpenRC nothing starts one for me
- Fix: `AddKeysToAgent yes` in `~/.ssh/config` + start the agent in `.xinitrc` before dwm. 1 passphrase per X session
- tmux panes only see the agent if the tmux server started after it
- Still keep the passphrase on the key. Agent = same speed, and the key stays protected

### X11 auth in distrobox
- GUI app in my box died with `Invalid MIT-MAGIC-COOKIE-1 key`. The dbus and Fontconfig errors around it were just noise
- Root cause: I renamed my laptop. The box kept the old hostname and sent a stale cookie from `~/.Xauthority`
- Fix: `xhost +si:localuser:$USER`. Only my user gets in. Plain `xhost +` opens X to everyone
- The cookie hex is a session key. Never paste it anywhere

### Bluetooth on Alpine
- `a2dp-sink profile connect failed: Protocol not available` = PipeWire's Bluetooth module wasn't loaded. I installed it while PipeWire was already running
- A reboot fixed it. Log timestamps showed `ControllerMode = bredr` did nothing, and it kills Bluetooth LE too, so revert it
- 2 changes before 1 fix? The log timestamps tell which one actually worked
- `bluetuith` > `bluetoothctl`. Same job, no scan spam

### How storage holds a bit
- HDD: the write head flips the magnetic direction of grains on the platter
- NAND: high voltage pushes electrons through an oxide layer into a trap. Trapped = 0, empty = 1
- NAND erases a whole block at once, so the SSD writes somewhere new and cleans up later (GC + TRIM). Run `fstrim -av` once in a while
- Every program/erase cycle wears the oxide. More bits per cell = fewer cycles (SLC ~100k, QLC ~1k)
- DRAM leaks in milliseconds, gets refreshed about every 64 ms, and loses everything without power

### Telegram + privacy
- Slow uploads on a free account = server-side throttle after the monthly quota, or the app transcoding the video first. Send as File to skip the compression
- Speedtest uses many parallel connections, Telegram uploads to 1 data center. A good speedtest says nothing about Telegram speed
- Cloud chats aren't E2E
- Architecture > jurisdiction: an app that stores no user ID has nothing to hand over (SimpleX Chat would be the best for "The Most Private Chat App" as I ever known at this day written)

### Workspace
- Correction to 12-09: warm light (2700-3000K) relaxes me. For focus the desk needs neutral 4000-5000K. Warm stays for ambience and night
- Command position: desk off the wall, back to the corner, eyes on the door. My brain stops checking behind me
- Light my face from the front, or I look dark on camera
- Fix the damp spot on the ceiling first, aesthetics later

### Minimum dose
- Bad day = 1 Duolingo lesson + 1 IELTS cue card out loud. Never zero, no guilt
- Book IELTS after 2 Sunday mocks in a row hit 7.5. Let the mock scores pick the date

## 2026-12-16
### Podman on OpenRC: stale namespace
- distrobox audio died. Inside the box `/run/user/1000` was empty and owned by 65534
- Root cause: rootless podman's pause process holds 1 mount namespace for every box. It got created before the tmpfs landed on `/run/user/1000`, and OpenRC keeps mounts private, so the box never saw it
- Restarting the box does nothing. `podman system migrate` kills the pause process, and the next podman call builds a fresh namespace
- Proof trick: compare inodes from both sides. Host said 1 (tmpfs root), box said 2234 (the empty dir underneath)

### RustDesk on musl
- RustDesk ships glibc builds only (.deb, .rpm, AppImage). On Alpine it lives in a Debian box
- `startx` from a TTY leaves `XDG_SESSION_TYPE=tty`, so RustDesk says `Unsupported display server tty, x11 expected`
- Fix: `export XDG_SESSION_TYPE=x11` in `.xinitrc` before dwm. X was fine the whole time (`DISPLAY=:0`)
- Check what the app actually reads before installing a whole display manager

### gh token scopes
- `gh auth refresh -r <scope>` mints a NEW token. The old one stays alive on GitHub until I revoke it
- Authorized OAuth Apps shows the combined scopes of every live gh token
- Least privilege: add `delete_repo`, run the job, remove it, revoke the old tokens
- Bulk delete: dry-run loop first (`echo` only), real loop second

### TrackPoint on the X13
- Elan stick: weak raw signal + conservative libinput defaults = slow cursor
- Range: libinput quirk `AttrTrackpointMultiplier` (1.5 to 2.5 for Elan). Feel: `AccelProfile adaptive` + `AccelSpeed`
- Test live with `xinput set-prop` first, write the config after
- Quirks aren't a stable libinput API. Recheck after big upgrades

### Publishing
- The original post lives on faustzero.one. Cross-post to dev.to with `canonical_url` so my site keeps the SEO credit
- Medium barely shows new accounts, the reach comes from publications. Add it after 5-10 posts
- Unpaid writing on the CV = Technical Writer (Independent), self-employed. "Writer at dev.to" reads like Forem pays me
- AI-text tells: generic "now that AI..." opener, "X alone isn't enough", lists of 3 abstract nouns, a neat moral at the end, zero specifics. Fix: 1 real story or number

### Learning stack
- HTB Academy = main source for Linux, networking, Bash, Python and CPTS. Cloud stays on CRC + Cantrill + Skill Builder
- Skill assessments without walkthroughs. Stuck = break, then retry
- Exam method: official practice exam for a raw score, AI turns the weak domains into a study path + quiz, retake. 700+ = ready

### Money & tax
- Frugal ≠ cheap. Spend low on bloat, high on growth, never cut maintenance (sleep, salat, real food)
- Filter: does it make me stronger, keep me running, or just feel good for 20 minutes?
- 0% income tax countries only work if I actually live there. As an Indonesian tax resident my worldwide income gets taxed anyway. So target remote-first companies that pay in USD
- In a lot of APAC the degree is the visa key (e.g. Japan's Engineer visa, Australia's no-degree route needs 8 yrs of experience)

## 2026-12-17
### Proof for the 12-15 X11 thing
- Reproduced it with Metrolist (YouTube Music client, glibc AppImage) in my Arch box
- Inside the box: `hostname` = still the old name, `xauth list` = the old name's cookie still sitting there, `xdpyinfo` = `Invalid MIT-MAGIC-COOKIE-1 key`
- So the theory was right, not just "the fix works"
- Moved `xhost +si:localuser:$USER` into `.xinitrc` before `exec dwm`, with a comment saying why
- Lesson: distrobox boxes don't follow the host when you rename it (?)

### git apply is not a commit
- Applied a patch to my site, switched back to main, deleted the branch. The local preview still showed the old look
- `git apply` only touches the working tree. Uncommitted changes come with me on `git switch`
- `git branch -D` only deletes the name. The files stay
- `git status` before switching branches. Always

### TrackPoint, again
- Checked: my stick has no `sensitivity` file in sysfs, the kernel gives me nothing to tune
- So the libinput quirk is the only real knob. Goal: hands stay on the laptop, no mouse

### HTTPS is the envelope, not the person
- HTTP = postcard. Anyone on the path (café WiFi, ISP, someone ARP spoofing the LAN) can read it, change it, or pretend to be the server
- The padlock = line is encrypted + cert checks out. That's it. Phishing sites get free certs too
- Try later: `tcpdump -A port 80` vs 443 on my own LAN

### Freelance
- Fixed price with no maintenance clause = fixing it for free next week
- Read the hidden maintenance cost before the budget

### Shipped
- Published my original FaustZero.One design system as an AGPL repo, live on design.faustzero.one
- Compared it to a stricter, cleaner version. Kept mine. It has more soul

## 2026-12-18
### dmenu can't see inside a box
- Apps in my Debian box didn't show up in dmenu
- `dmenu_run` only reads the host `$PATH`. The binary lives in the container, so the host never sees it
- Fix, inside the box: `distrobox-export --bin /usr/bin/<app> --export-path ~/.local/bin`. It makes a small wrapper on the host that enters the box for me
- `--app` makes a `.desktop` file instead. dmenu doesn't read those
- `~/.local/bin` has to be in PATH from `~/.profile`, not `.ashrc`. dwm gets its env from login, not from my interactive shell
- Stale list? `rm ~/.cache/dmenu_run`
- No more st, distrobox enter, type the app name. 1 dmenu keystroke now

### apt update is not apt install
- `apt update <file>.deb` installs nothing. It only refreshes the package lists
- Local file = `apt install ./<file>.deb`. The `./` tells apt it's a file, not a package name

### slstatus WiFi died
- The WiFi signal in my bar broke after kernel 7.3
- Workaround: read the signal from `iw dev wlan0 link` with awk. Percentage is back
- Real fix belongs upstream. Maybe my first patch to suckless (?)

### Session cookies are passwords
- Most unofficial download CLIs want your login cookie
- That cookie = full access to your account. Whoever has it is logged in as you
- Read the whole script first, run it in a container, use a throwaway account. Leaked? Log out of every session

### Hacker News
- Y Combinator (startup accelerator) runs it
- The title opens the external link. The "N comments" link is the actual discussion, that's where the value is
- The domain next to the title tells you where you're going before you click

### FOSS video
- PeerTube = self-hosted, federated YouTube. Has live streaming. Monetization only through plugins or donation links
- Owncast = self-hosted Twitch, 1 streamer per server

### Friday
- Al-Kahfi: the window runs from Maghrib Thursday to Maghrib Friday. Fine to split it into 2 sittings

### Lore
- Dune (1965) came before 40k (1987). The Navigators, the AI ban and the God Emperor all come from Dune
- Warp = Immaterium. Same place, different names

## 2026-12-19
### `su` gave me root with no password
- Typed `su` in st and got a root shell instantly. No password asked. Thought my opsec was dead
- Root cause: root had an empty password (`root:::0:::::` in `/etc/shadow`). Probably skipped it during `setup-alpine` (?). busybox `su` doesn't ask when that field is empty
- Same hole on the TTY: anyone holding my laptop could log in as root, no `su` needed
- Fix: `doas passwd -l root`. `-l` LOCKS root, it doesn't set a password. So `su` now says `Authentication failure`, and that's the point
- Admin stuff goes through doas now: `doas <cmd>`, `doas -s`, or `doas su -` for a clean root shell
- 1 credential, no root login, everything in syslog
- Check yours: `doas grep '^root:' /etc/shadow`

### Reboot without doas
- `loginctl reboot` / `loginctl poweroff` work as a normal user. elogind + polkit-elogind handle it
- Check: `echo $XDG_SESSION_ID`. Not empty = good
- No nopass rule in doas.conf needed. I just type it in dmenu

### Crackling audio in my Arch box
- Metrolist in the box crackled on some songs. RAM and CPU had nothing to do with it
- Crackle = xrun: the buffer runs dry before it gets refilled
- `pw-top`: ERR kept climbing only on 44100 Hz songs. 48000 Hz songs stayed clean
- Bigger buffers (`PULSE_LATENCY_MSEC`, force-quantum 1024) didn't help. Forcing the rate to 44100 fixed 44.1k songs but broke the 48k ones
- So the app underruns when the song rate ≠ the PipeWire graph rate
- Fix I'm running: `default.clock.allowed-rates = [ 44100 48000 ]` in `~/.config/pipewire/pipewire.conf.d/`, restart PipeWire, the graph follows the song (?)
- Lesson: read the numbers first, then touch the buffers

### Line breaks in Markdown
- `line\` at the end = `<br>`. I can see it, and editors won't delete it
- 2 trailing spaces also work, but they're invisible. Neovim or a formatter can strip them without me noticing
- New idea = blank line = new paragraph
- `</br>` isn't real HTML, it's `<br>`. Browsers silently fix it, that's why I never noticed

### Active Directory
- Not "cloud" or "security". It's identity, and both sides touch it
- Azure AD got renamed to Microsoft Entra ID
- Identity is the new perimeter
- My order: cloud IAM first (AWS IAM, roles, policies, federation). AD attacks = CTF side quest. Samba AD DC for a FOSS lab

### Health psyops (the documented ones)
- 1960s: the sugar industry paid Harvard researchers, and the blame moved to fat
- Spot reduction isn't real. Crunches don't burn belly fat
- Detox teas, alkaline water = grift
- GMO safety = scientific consensus. Ultra-processed food is a different fight, don't bundle them
- 3 questions for any claim: who profits? what's the evidence? is it selling something?

## 2026-12-20
### Mister Download Manager on musl
- Upstream ships no musl build, so I built it myself from source (Rust, 808 crates, ~19 min with fat LTO)
- `RUSTFLAGS="-C target-feature=-crt-static"`, so it links dynamically against musl instead of going static
- busybox ash has no brace expansion. `install foo.{a,b}` doesn't work, install files one by one
- apk conflict (ada-libs, nodejs vs telegram-desktop) = my repos were still pinned to v3.24 while v3.25 was out. Fix `/etc/apk/repositories`, then `apk upgrade --available`
- The yt-dlp it auto-downloads is glibc, so it dies with "no such file or directory". The file exists, the glibc loader doesn't. Pointed MDM at `/usr/bin/yt-dlp` from apk instead
- Next: upstream issue + PR, then a fork that builds musl releases with Actions

### Merging suckless upstream
- Brought my dwm, dmenu and st forks up to upstream (dwm 6.8, dmenu 5.4, st 0.9.3)
- Flow: `backup-pre-update` branch, fetch, merge, build, test. Never force push
- Gotcha: no apostrophes inside the `sh -c '...'` block in `.xinitrc`. One `'` closes the quote early
- Sanitize screenshots before posting (AWS IDs, WiFi names)

### GPT 6.3 Astra vs Claude
- Got ChatGPT Plus level again, mostly because I was tempted by GPT 6.3 Astra
- My setup there isn't done yet, so it's not a fair fight (?)
- Voice mode is really great tho. Feels so natural
- Haven't really used Dots yet
- Still comfortable with Claude: Opus 5.5 + Duet. Lots of people say Astra is better, but familiar tools + my own setup > hype
- Duet = repeat/background stuff. Normal chat = focused work

### Distro notes
- Rolling = always updating (Alpine edge, Debian testing/unstable). Point = fixed releases (Alpine stable). Ubuntu has no official rolling branch
- Gentoo compiles from source with USE flags, but it has an official binhost since late 2023, so not everything has to compile anymore
- ChromeOS is built with Portage, Gentoo's package manager
- Waydroid needs Wayland + binder in the kernel. On X11/dwm it runs inside a nested compositor (cage or weston) (?)

### lz1
- Alpine stays the base for now. Borrow ideas from Tiny Core, oasis, KISS and ChromeOS, don't fork any of them (?)
- What I like about ChromeOS is how snappy it feels
- Possible budget: boot < 10 s, idle RAM < 150 MB, ISO < 300 MB

### Shipped / drafted
- GitHub profile overhaul: new README, bio, pinned repos, cleaned up old repos
- CRC chunk 1 drafted: S3 + CloudFront (OAC) + ACM
- `aws login` needs aws-cli >= 2.32

### Remote IT, Dec 2026
- Seniority matters more than the job title
- Remote share of software job posts keeps shrinking (30.8% in Aug 2026)

## 2026-12-21

### AI experience

#### ChatGPT: a few days later

- Came back to ChatGPT for GPT-6.3 Astra, somehow ended up enjoying GPT-6.2 Sol more
- Astra is arguably superior in raw intelligence, but Sol Medium feels like the sweet spot for daily work. Even compared to Astra Low / Medium / High
- Sol Instant is surprisingly enjoyable too. Fast, straight to the point, and unlimited without consuming the shared allowance
- Intelligent UI is a big deal for my ADHD brain: colored labels, status badges, progress bars, interactive cards and sliders. All native inside the chat
- Still prefer Claude Opus 5.5's writing style tho. More tactical, less verbose
- Claude Artifacts also has the design system workflow I like. Haven't found a direct equivalent in ChatGPT yet

#### Allowance

- Sol Medium feels almost unlimited compared to the heavier models. Not literally unlimited, just much more efficient in my daily usage
- OpenAI increased Astra 6.3's included usage to 3x compared to 6.2 Astra
- Astra 6.3 feels more economical than the older Astra models, but compared to Opus 5.5 on a comparable $20 subscription? Pretty close so far
- Opus 5.5 High somehow feels more expensive to use than it did around launch (?)
- Still subjective. Haven't measured the actual allowance consumed per identical task

#### Native multi-agent orchestration

- Tested a hybrid setup: Sol Medium as root, Astra Medium as strategic planner, Sol Medium as executor
- Real subagents, sequential handoff, native interactive UI in the final response. No HTML workaround
- Also ran an identical-prompt benchmark with a separate blind evaluator: Sol Medium 47.5/50, Astra Medium 47/50
- One prompt, practically a tie. Not proof that Sol is smarter
- Explicit model overrides were accepted, but the actual backend model IDs still need verification through usage analytics or runtime traces
- Agent self-report != runtime metadata
- New approach: Sol by default, escalate to Astra when the task actually needs it (?)

#### Voice mode

- GPT Live: 9/10. Feels like talking to an actual person
- Claude Voice: 7.5/10. Pretty good, but GPT feels more natural
- Gemini Live: 3/10. Still sounds robotic to me, even on the Pro plan. Probably one of Gemini's biggest weaknesses
- Free ChatGPT users can try the limited Live 1.2 Quip model before subscribing
- Only a few days into this setup. Will see how it holds up after a few weeks of actual work

### Self-check
- Too much checking on my phone. Wasted my workout time window, need to get better next time
- Last night's screen time: 10h 20m, and IG + Threads were ~4h of it. Set a 30 min limit on each, removed both from the home screen
- Always bring a peci when I leave the house, or at least a cap. So I'm ready to pray outside / at the masjid

### Workout log goes public
- Started posting a daily workout log on my blog. Rest days count too
- PR: ring pull-up, 9 reps
- Before posting gym photos: check the EXIF, no GPS
- `<img>` width + height have to be the real size. Wrong numbers = the browser reserves the wrong box and the page jumps when the photo loads
- Check the real size with `file image.webp`, don't guess
- Edited a published post? Add `Date-updated`

### Who pushes as me
- Any tool with push access can commit with my name in the author field. The author field is just text, anyone can type it
- Signed commits + a ruleset that requires them = only my key makes a "Verified" commit
- My rule now: AI gives me a patch, I apply and push it myself
- Removing something from git history = git filter-repo + force push. Painful, so think before the first commit

### Data center noise
- Server rooms are loud, but the building holds the sound in
- What neighbors actually hear is the outside gear: cooling units, fans, trafo, diesel gensets (especially during genset tests)
- Normal dBA readings undercount low-frequency hum
- If someone corrects me with data, say so in public. That builds credibility, it's not weakness

### Small words
- 1st POV = I (my story), 2nd = you (tutorials), 3rd = he/she/they (someone else's story). A blog can mix: "I" for the story, "you" for the steps
- settle in = stay, settle a bill = finish it, settle for = accept less
- LK emiten = laporan keuangan of a listed company. Red flag: profit up, operating cash flow negative


## 2026-12-22

### Neovim clipboard
- `y` copies into a Vim register, so I can't necessarily paste it into another app
- `V` to select lines, then `"+y` to copy to the system clipboard
- `"+p` to paste from it
- On X11, Neovim needs a clipboard provider like xclip. Check with `:checkhealth vim.provider`
- I should get comfortable with the built-in stuff before touching any plugins

### Alpine package cleanup
- Been checking how much of my system actually needs GNU utilities when I already have BusyBox
- `apk info -r <package>` shows which installed packages depend on it
- `/etc/apk/world` tells me what I explicitly asked apk to keep installed
- `apk del --simulate tar` showed that only GNU tar would be removed
- BusyBox can handle most of my basic shell tasks, but some packages still need GNU tools
- Check dependencies before removing stuff. Minimalism shouldn't break my working setup

### Tilde expansion
- `~` at the beginning of an unquoted shell word expands to a home directory
- `~/Project/~faustzero1/` works because the second tilde is just part of the directory name
- When I'm already inside Project, use `cd ./~faustzero1` to avoid ambiguity
- Small thing, but worth knowing when writing portable shell scripts

### German: wandern
- ich wandere = I hike
- du wanderst = you hike
- er/sie wandert = he/she hikes
- der Wanderer = the hiker
- Same verb, different endings depending on the subject

### Independent tech blogging
- Most Alpine Linux content revolves around containers. I'm running it on bare metal as my daily driver
- Could document my actual experience using Alpine for Cloud/DevOps work: musl compatibility, OpenRC, BusyBox, rootless Podman, etc.
- If I want people to discover faustzero.one through search engines or AI, I need more original technical notes that are worth referencing
- Turn real problems I encounter into public documentation (?)

## 2026-12-23

### WiFi on Alpine, again
- `wpa_cli` kept saying `Failed to connect`. Turns out wpa_supplicant needs a control interface for the CLI to talk to it
- Fix: `ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=wheel` in `/etc/wpa_supplicant/wpa_supplicant.conf`, then restart the service
- `wpa_cli list_networks` to see my saved networks, `select_network <id>` to switch
- Alpine warned me about wpa_supplicant running as root. It'll default to a dedicated user in a future release

### Linux hardening
- Someone doesn't need root to wipe my entire `/home`. My own user already has enough permission
- Disk encryption protects my data when the laptop is off, not when my session is unlocked
- Backup that my daily user can delete = still vulnerable to anything running as that user
- Need to test the restore too. Target: recover my entire `/home` in under 1 hour

### RAG
- RAG = Retrieval-Augmented Generation
- Instead of training an LLM on my own data, retrieve the relevant stuff and feed it into the context when needed
- Markdown + SQLite might be enough for a small knowledge base. Do I even need a vector DB yet (?)

### Bug bounty
- BAC = Broken Access Control. The server lets me access something my account shouldn't be allowed to
- VDP = Vulnerability Disclosure Program. Valid reports don't necessarily get paid
- PortSwigger Web Security Academy for hands-on web security labs
- Still sticking with Cloud/DevOps as my main path. Bug bounty can wait (?)

### SOC fundamentals
- SIEM = collects and correlates security logs
- EDR = detects and responds to threats on endpoints
- IDS = detects suspicious traffic and alerts
- IPS = can block suspicious traffic inline

### daily.dev vs dev.to
- daily.dev = find and read developer content
- dev.to = publish articles and interact with other devs
- My own site stays the canonical source

Keep Moving Forward.
