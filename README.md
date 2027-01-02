# TIL

## 2027-01-02
### upstream contribution workflow

- an open GitHub issue doesn't necessarily mean the problem still exists
- check open PRs, merged PRs and recent commit history before working on an issue
- reproduce the problem against the latest HEAD
- confirm the expected behavior with the maintainer when the requirements are ambiguous
- avoid spending hours implementing something that has already been fixed

### Amazon DocumentDB change streams

- Amazon DocumentDB is an AWS-managed document database with MongoDB compatibility
- change streams allow applications to observe database changes as events
- events can represent insert, update, replace and delete operations
- `updateDescription` describes which document fields were modified or removed
- `fullDocument` allows applications to retrieve the complete document when configured appropriately
- MongoDB compatibility doesn't necessarily mean identical behavior across every feature

### software patch workflow

- audit the latest HEAD before making changes
- keep each patch scoped to a specific problem
- include regression tests to prevent previously fixed behavior from breaking
- update the README when functionality or usage changes
- verify functionality and visual appearance before committing
- shipped and pushed P04 of my workout project using this workflow

### speaker time alignment

- sound travels at approximately 343 m/s in air at 20°C
- equivalent to 34.3 cm per millisecond
- delay in ms = distance difference in meters / 343 * 1000
- every 1 meter of additional travel distance introduces roughly 2.9 ms of delay
- delayed speaker systems can compensate for differences in sound arrival time
- measure the actual acoustic distance rather than relying on a fixed golden ratio

### speaker power vs coverage

- wattage alone doesn't determine the ideal distance between speakers
- speaker sensitivity, SPL, dispersion and listening distance also matter
- doubling amplifier power theoretically increases SPL by approximately 3 dB under identical conditions
- outdoor and large-room sound systems require coverage planning and time alignment

### local vs cloud TTS

- TTS = Text-to-Speech
- cloud TTS depends on remote inference infrastructure
- local TTS runs inference directly on the user's hardware
- local TTS can provide offline functionality, better privacy and independence from API quotas
- voice naturalness depends on the underlying model rather than whether it runs locally or remotely

### repeating calendars

- 1999 and 2027 share the same Gregorian calendar layout
- both are common years with 365 days starting on Friday
- 2 years share the same calendar layout when they have the same starting weekday and leap year status
- movable holidays don't necessarily fall on the same dates

## 2027-01-01
### Cloudflare WARP on Alpine Linux

- Cloudflare WARP can be used through WireGuard without installing the official WARP client
- `wgcf` is an unofficial CLI that generates WireGuard profiles for WARP
- `wg-quick` manages the WireGuard interface, routing and DNS configuration
- the official WARP client also supports MASQUE as an alternative tunnel protocol
- WireGuard and MASQUE configurations aren't interchangeable
- https://github.com/ViRb3/wgcf

### resolvconf

- `/etc/resolv.conf` contains the system's DNS resolver configuration
- multiple services modifying this file can cause configuration conflicts
- encountered a `resolvconf: signature mismatch` error while setting up WARP on Alpine
- `resolvconf -u` regenerates the resolver configuration
- resolved the issue and got WARP working on my Alpine setup

### GitHub issue lifecycle

- an issue tracks a bug, feature request or other development task
- a pull request proposes changes to the codebase
- merging a linked PR into the default branch can automatically close its associated issue
- accidentally closing an issue doesn't mean the underlying bug has been fixed
- reproducible bug reports and upstream contributions can also serve as portfolio evidence

### GPON, OLT and ONT

- GPON = Gigabit Passive Optical Network
- OLT = Optical Line Terminal, typically located on the provider's side
- ONT = Optical Network Terminal, located on the customer's side
- passive optical splitters distribute the fiber connection from an OLT to multiple ONTs
- GPON refers to the network technology, while OLT and ONT refer to the equipment

### Ethernet port flexibility

- LAN and WAN describe the logical roles of network interfaces
- an Ethernet port isn't inherently restricted to either role
- software, switch architecture and hardware capabilities determine whether a port can be reassigned
- installing alternative firmware requires compatibility with the device's SoC, bootloader and peripheral drivers

### ChromiumOS architecture

- separates system software from persistent user data
- uses a read-only root filesystem and verified boot
- maintains 2 root filesystem partitions for system updates
- updates can be applied to the inactive partition while the current system remains running
- the system can revert to the previous version if the update fails to boot
- interesting architectural reference for building a lightweight and maintainable desktop OS

### cross-platform application compatibility

- Wine implements Windows API compatibility on Unix-like systems
- Waydroid runs Android inside Linux containers
- Darling aims to provide macOS application compatibility on Linux
- these approaches don't necessarily require running a full virtual machine
- application compatibility varies depending on the implementation

### display brightness

- nits measure display luminance in cd/m²
- HBM (High Brightness Mode) typically activates under strong ambient lighting or specific display conditions
- peak brightness is often measured over a limited screen area under specific conditions
- advertised peak brightness doesn't necessarily represent sustained full-screen brightness
- HBM is generally a more relevant metric for outdoor visibility

## 2026-12-31
### Hugging Face

- basically GitHub for machine learning models and datasets
- provides Git-based repositories for model weights, datasets and ML projects
- model cards document capabilities, limitations, licensing and evaluation results where available
- Spaces allows developers to host interactive ML demos
- Inference Providers allows users to run supported models remotely without owning the required hardware
- https://huggingface.co/

### cloud gaming

- the game runs on a remote server while my local device receives the video stream and sends input
- bandwidth determines how much data can be transferred
- latency determines how quickly data travels between endpoints
- jitter measures variations in latency
- packet loss can cause stuttering and degraded stream quality
- having a 300 Mbps connection doesn't necessarily guarantee a good cloud gaming experience
- test the connection directly against the cloud gaming server

### CPU-specific software optimization

- software can be compiled with optimizations targeting specific CPU instruction sets
- x86-64-v2, x86-64-v3 and x86-64-v4 represent different instruction set requirements
- CachyOS provides architecture-optimized packages and customized Linux kernels
- optimized binaries may improve performance at the expense of compatibility with older hardware
- actual performance improvements depend on the workload

### AI output quality evaluation

- evaluating AI-generated output requires explicit quality criteria
- detecting common AI slop patterns is useful but doesn't guarantee good output
- factual accuracy, functionality and relevance still need to be verified
- a higher evaluation score means little if the scoring methodology itself is flawed

### hydraulic ram pump

- also known as a hydram pump
- uses the energy of flowing water to pump a portion of that water to a higher elevation
- operates through the water hammer effect, where a sudden change in water velocity generates a pressure surge
- requires a continuous water source and sufficient elevation difference
- doesn't require an electric motor
- technically not a perpetual motion machine since flowing water provides the energy

### certificate vs certification

- a certificate of completion generally proves that someone completed a course or program
- a professional certification typically validates knowledge or competency against defined assessment criteria
- both can be listed on LinkedIn but don't necessarily carry the same industry recognition
- evaluate the actual skills gained and employer recognition before spending time on another course

## 2026-12-30
### application-level DNS troubleshooting

- working system DNS resolution doesn't guarantee that every application can resolve domains
- an application may implement its own DNS resolver instead of relying on the system resolver
- test system-level and application-level DNS resolution separately to isolate the problem
- encountered this issue while testing Blood Browser with my local router DNS

### reproducible bug reports

- include the environment, reproduction steps, expected behavior, actual behavior and diagnostic output
- verify whether the issue has already been reported before submitting a new one
- reported a DNS resolution issue to Blood Browser upstream
- https://github.com/context-dot-dev/blood-browser/issues/1062

### native compilation vs static linking

- native compilation produces machine code for a target architecture
- a native binary can still depend on shared libraries
- static linking embeds the required library code into the executable
- glibc compatibility and musl compatibility are separate concerns from CPU architecture
- compiling to native code doesn't automatically make a binary compatible with Alpine Linux

### Terraform

- an Infrastructure as Code (IaC) tool for provisioning and managing infrastructure
- uses declarative configuration to describe the desired infrastructure
- `terraform plan` previews infrastructure changes
- `terraform apply` executes the changes
- Terraform state maps declared resources to actual infrastructure resources
- Terraform primarily provisions infrastructure while Kubernetes orchestrates containerized workloads

### Oasis Linux

- a minimal Linux distribution with a fully statically linked base system
- even its display server (velox) and web browser (NetSurf) are statically linked
- static linking doesn't necessarily result in massive binaries
- library selection, dependency size and application complexity also matter
- https://github.com/oasislinux/oasis

### KISS Linux

- an independent source-based Linux distribution focused on simplicity
- uses musl and BusyBox by default
- its package manager is written in POSIX shell
- compared to Alpine, KISS puts more responsibility for building and maintaining the system on the user
- https://kisscommunity.org/

### Blood programming language

- a statically typed general-purpose language from the developers behind OpenCode
- compiles to native machine code and WebAssembly
- uses ownership-based memory management without a garbage collector
- compiler host requirements and supported compilation targets are 2 different things
- still in pre-alpha, interesting for experimentation but too early for production adoption
- https://github.com/anomalyco/blood

### SMTP identity and reverse DNS

- A records resolve hostnames to IP addresses
- PTR records resolve IP addresses back to hostnames
- SMTP servers identify themselves through HELO or EHLO
- PTR configuration is typically controlled by the IP address provider
- configuring SPF, DKIM and DMARC alone doesn't guarantee a perfect email deliverability score

## 2026-12-29
### Kubernetes

- an open source container orchestration platform
- automates container deployment, scaling, load balancing and recovery
- the control plane manages the cluster while worker nodes run application workloads
- Kubernetes continuously reconciles the actual state with the desired state
- probably overkill for most of my current small personal projects

### Talos Linux

- a minimal immutable Linux OS specifically designed for Kubernetes
- no traditional shell, SSH or package manager
- system administration happens through an API using `talosctl`
- uses declarative machine configuration
- can run on bare metal, virtual machines and cloud infrastructure
- https://docs.siderolabs.com/

### general-purpose vs purpose-built OS

- Alpine Linux is a minimal general-purpose Linux distribution
- Talos Linux is a purpose-built Kubernetes OS
- a smaller installation footprint doesn't necessarily make an OS better suited for a specific workload
- Talos sacrifices general-purpose flexibility to reduce configuration drift and attack surface

### SOC analyst tiers

- L1 typically handles alert monitoring and initial triage
- L2 handles deeper investigation and incident response
- L3 typically handles advanced investigations, threat hunting and detection engineering
- responsibilities and tier structures vary between organizations

### hardware performance efficiency

- performance per watt measures computational performance relative to power consumption
- performance per rupiah measures computational performance relative to acquisition cost
- newer hardware doesn't necessarily offer better performance per rupiah
- consider the entire platform cost, upgrade path and actual workload instead of comparing CPU prices alone

### AMD integrated graphics

- Ryzen 9 7900 has integrated Radeon graphics despite having no G suffix
- a dedicated GPU isn't mandatory for basic desktop usage
- Ryzen 5 5600G and 5600GT both use Zen 3 with 6 cores, 12 threads and integrated graphics
- 5600GT has a higher maximum boost clock (4.6 GHz vs 4.4 GHz) but a lower base clock

### AI model classification

- frontier refers to models near the leading edge of AI capabilities
- flagship refers to a provider's premium or leading model offering
- these terms don't have universally agreed technical thresholds
- a newer mid-tier model can outperform an older flagship model
- model selection should depend on the actual workload, latency and cost rather than branding alone

## 2026-12-28
### APK dry run

- `apk add --simulate <package>` shows the planned package installation without modifying the system
- useful for inspecting transitive dependencies before installing software
- my SXMO installation simulation pulled in 143 packages, including GNU coreutils
- worth checking dependencies before adding software to a minimal Linux environment

### minimal mobile Linux UI

- a mobile Linux interface can be assembled from independent components
- dwm for window management
- dmenu for application launching
- st for terminal emulation
- svkbd for on-screen keyboard
- lisgd for touchscreen gestures
- Xephyr can be used to test an X11 environment inside an existing X11 session

### dwm gaps

- upstream dwm doesn't provide configurable window gaps by default
- gaps can be implemented through patches or direct source modification
- vanitygaps provides more granular control over inner and outer gaps

### LLM ablation

- ablation modifies certain components or representations within a model
- abliteration attempts to reduce refusal behavior by removing or suppressing refusal-related directions
- reduced refusal doesn't necessarily mean higher intelligence
- abliteration can also affect the original model's capabilities

### LLM API pricing

- raw token count and weighted token consumption can be different
- some API providers apply different multipliers depending on the model, input and output tokens
- check the actual billing mechanism before comparing tokens per dollar between providers

### LLM inference latency

- TTFT (time to first token) measures how long it takes for the first output token to appear
- TPS (tokens per second) measures generation throughput
- end-to-end latency measures the total time required to complete a response
- inference provider, reasoning effort and server load can affect response speed even when using the same model

### AI tool selection

- use the fastest model that can reliably handle the current task
- higher intelligence has diminishing returns on simple tasks
- researching alternative AI providers without an actual use case can turn into productive procrastination
- benchmark tools against real workloads instead of hypothetical future needs

## 2026-12-27
### Nix vs NixOS

- Nix is a package manager that can run independently of NixOS
- NixOS extends the Nix approach to system-wide configuration
- system configurations can be version controlled, rebuilt and rolled back
- GNU Guix follows a similar functional package management approach but uses Guile Scheme

### Alpine Linux Backup Utility (LBU)

- LBU = Local Backup Utility
- Alpine's native mechanism for persisting configuration changes, particularly useful in diskless installations
- `lbu status` shows configuration changes
- `lbu commit` saves changes into an apkovl archive
- LBU handles configuration persistence rather than full system snapshots

### APK world

- `/etc/apk/world` contains the explicitly requested packages and package constraints
- APK resolves the dependencies automatically
- the world file can serve as a minimal package manifest when reproducing an Alpine Linux installation
- it doesn't lock every installed dependency to an exact version by default

### declarative vs imperative configuration

- declarative = describe the desired state of the system
- imperative = describe the steps required to reach that state
- Alpine Linux can adopt a hybrid approach using APK world, POSIX shell, Git, OpenRC and LBU
- potentially useful for LayerZero1 without having to introduce another package manager

### targeted regression testing

- after fixing specific issues, retest the affected behavior against the original acceptance criteria
- check related functionality for unintended regressions
- avoid introducing unrelated changes during the verification phase

### German e.V.

- e.V. = eingetragener Verein (registered association)
- a legal structure commonly used by German nonprofit and community organizations
- examples in the FOSS ecosystem include suckless.org e.V. and Codeberg e.V.
- being an e.V. doesn't automatically grant charitable or tax-exempt status

## 2026-12-26
### public web app abuse prevention

- a web app doesn't necessarily need an authentication system to prevent abuse
- rate limiting restricts how often a client can send requests
- CAPTCHA helps mitigate automated spam
- enforce input validation, payload size limits and request timeouts on the server side
- AWS Budget alerts help detect unexpected spending but aren't a hard spending limit
- consider the cost of abuse before exposing an endpoint to the public

### atomic commits

- one commit = one logical change
- makes code review, debugging and reverting changes easier
- especially useful when developing with AI assistance
- review and understand each diff before committing instead of blindly accepting an entire generated codebase

### bootstrap installer

- a bootstrap script can automate the installation of packages, dotfiles and system configurations on a fresh Linux installation
- idempotency means running the same script multiple times should leave the system in the same intended state
- use POSIX shell for portability across different Unix-like environments
- inspect remote scripts before executing them with `curl | sh`

### AI prompt robustness

- prompt robustness refers to how well a model handles ambiguous, incomplete or poorly structured prompts
- in my experience, GPT-6.2 Sol is more forgiving of messy prompts than Claude Opus 5.6
- a well-structured prompt with explicit constraints and acceptance criteria is still preferable for complex engineering tasks

### AI skills and context bloat

- loading multiple skills with overlapping instructions can introduce unnecessary context and conflicting rules
- use the most relevant skill for the task
- combine skills when they serve different purposes
- more instructions don't necessarily translate to better output

### interactive AI bootcamp

- using AI to generate an on-demand interactive crash course
- learn a concept, answer a question, get corrected, then apply it through a practical task
- the learning material can adapt to my existing knowledge and understanding
- personally this works better for my learning momentum than watching hours of video courses

### NextWork

- a project-based platform for learning cloud computing and DevOps
- provides guided hands-on AWS projects with documentation
- useful for discovering portfolio project ideas and practicing specific AWS services
- https://nextwork.ai/

### project parking

- maintain a dedicated repository for project ideas that aren't currently being executed
- document the problem, proposed solution, scope and implementation plan in Markdown
- keep unvalidated ideas separate from active projects
- revisit them when there's actual capacity to execute

## 2026-12-25
### dwm customization

- `config.h` handles colors, fonts, tags, keybindings and window rules
- changing behavior beyond what the config exposes requires modifying `dwm.c` itself
- dwm configuration is compiled into the binary
- keep the old configuration in a legacy branch instead of maintaining multiple copies of the same repo

### AI and proof of concept

- AI reduces the time needed to turn an idea into a working PoC
- more time can be spent exploring and validating the idea instead of getting stuck on technical implementation
- a working PoC still needs proper testing before becoming a production-ready product

### Personal knowledge management

- keeping my TIL separate from my personal website makes it easier to publish directly from the GitHub web interface
- less friction = easier to stay consistent
- not everything I learn needs to become a full blogpost

## 2026-12-24
### GitHub Mermaid vs SVG

- Mermaid lets me write diagrams as text directly in Markdown
- GitHub supports Mermaid natively, but I encountered rendering issues in the README preview
- static SVG gives me full control over typography, colors and layout without relying on Mermaid rendering
- Mermaid for quick documentation, SVG for custom branded diagrams

### AI reasoning effort

- model capability and reasoning effort are 2 different things
- higher reasoning effort gives the model more computational budget to work through a problem
- it doesn't mean the model has to think until a fixed deadline
- high effort for complex engineering problems, low effort for rapid back-and-forth
- waiting too long for AI to think is a momentum killer

### RFC

- RFC = Request for Comments
- a series of documents describing internet protocols, standards, technical proposals and other technical information
- not every RFC is an internet standard
- RFC Editor handles the publication and archival of RFCs
- https://www.rfc-editor.org/

## 2026-12-23
### WiFi on Alpine, again
- `wpa_cli` kept saying `Failed to connect`. turns out wpa_supplicant needs a control interface for the CLI to talk to it
- fix: `ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=wheel` in `/etc/wpa_supplicant/wpa_supplicant.conf`, then restart the service
- `wpa_cli list_networks` to see my saved networks, `select_network <id>` to switch
- Alpine warned me about wpa_supplicant running as root. it'll default to a dedicated user in a future release

### Linux hardening
- someone doesn't need root to wipe my entire `/home`. my own user already has enough permission
- disk encryption protects my data when the laptop is off, not when my session is unlocked
- backup that my daily user can delete = still vulnerable to anything running as that user
- need to test the restore too. target: recover my entire `/home` in under 1 hour

### RAG
- RAG = Retrieval-Augmented Generation
- instead of training an LLM on my own data, retrieve the relevant stuff and feed it into the context when needed
- Markdown + SQLite might be enough for a small knowledge base. do i even need a vector DB yet (?)

### Bug bounty
- BAC = Broken Access Control. the server lets me access something my account shouldn't be allowed to
- VDP = Vulnerability Disclosure Program. valid reports don't necessarily get paid
- PortSwigger Web Security Academy for hands-on web security labs
- still sticking with Cloud/DevOps as my main path. bug bounty can wait (?)

### SOC fundamentals
- SIEM = collects and correlates security logs
- EDR = detects and responds to threats on endpoints
- IDS = detects suspicious traffic and alerts
- IPS = can block suspicious traffic inline

### daily.dev vs dev.to
- daily.dev = find and read developer content
- dev.to = publish articles and interact with other devs
- my own site stays the canonical source

## 2026-12-22
### Neovim clipboard
- `y` copies into a Vim register, so i can't necessarily paste it into another app
- `V` to select lines, then `"+y` to copy to the system clipboard
- `"+p` to paste from it
- on X11, Neovim needs a clipboard provider like xclip. check with `:checkhealth vim.provider`
- i should get comfortable with the built-in stuff before touching any plugins

### Alpine package cleanup
- been checking how much of my system actually needs GNU utilities when i already have BusyBox
- `apk info -r <package>` shows which installed packages depend on it
- `/etc/apk/world` tells me what i explicitly asked apk to keep installed
- `apk del --simulate tar` showed that only GNU tar would be removed
- BusyBox can handle most of my basic shell tasks, but some packages still need GNU tools
- check dependencies before removing stuff. minimalism shouldn't break my working setup

### Tilde expansion
- `~` at the beginning of an unquoted shell word expands to a home directory
- `~/Project/~faustzero1/` works because the second tilde is just part of the directory name
- when i'm already inside Project, use `cd ./~faustzero1` to avoid ambiguity
- small thing, but worth knowing when writing portable shell scripts

### German: wandern
- ich wandere = i hike
- du wanderst = you hike
- er/sie wandert = he/she hikes
- der Wanderer = the hiker
- same verb, different endings depending on the subject

### Independent tech blogging
- most Alpine Linux content revolves around containers. i'm running it on bare metal as my daily driver
- could document my actual experience using Alpine for Cloud/DevOps work: musl compatibility, OpenRC, BusyBox, rootless Podman, etc
- if i want people to discover faustzero.one through search engines or AI, i need more original technical notes that are worth referencing
- turn real problems i encounter into public documentation (?)

## 2026-12-21
### AI experience

#### ChatGPT: a few days later

- came back to ChatGPT for GPT-6.3 Astra, somehow ended up enjoying GPT-6.2 Sol more
- Astra is arguably superior in raw intelligence, but Sol Medium feels like the sweet spot for daily work. even compared to Astra Low / Medium / High
- Sol Instant is surprisingly enjoyable too. fast, straight to the point, and unlimited without consuming the shared allowance
- Intelligent UI is a big deal for my brain: colored labels, status badges, progress bars, interactive cards and sliders. all native inside the chat
- still prefer Claude Opus 5.5's writing style tho. more tactical, less verbose
- Claude Artifacts also has the design system workflow i like. haven't found a direct equivalent in ChatGPT yet

#### Allowance

- Sol Medium feels almost unlimited compared to the heavier models. not literally unlimited, just much more efficient in my daily usage
- OpenAI increased Astra 6.3's included usage to 3x compared to 6.2 Astra
- Astra 6.3 feels more economical than the older Astra models, but compared to Opus 5.5 on a comparable $20 subscription? pretty close so far
- Opus 5.5 High somehow feels more expensive to use than it did around launch (?)
- still subjective. haven't measured the actual allowance consumed per identical task

#### Native multi-agent orchestration

- tested a hybrid setup: Sol Medium as root, Astra Medium as strategic planner, Sol Medium as executor
- real subagents, sequential handoff, native interactive UI in the final response. no HTML workaround
- also ran an identical-prompt benchmark with a separate blind evaluator: Sol Medium 47.5/50, Astra Medium 47/50
- one prompt, practically a tie. not proof that Sol is smarter
- explicit model overrides were accepted, but the actual backend model IDs still need verification through usage analytics or runtime traces
- agent self-report != runtime metadata
- new approach: Sol by default, escalate to Astra when the task actually needs it (?)

#### Voice mode

- GPT Live: 9/10. feels like talking to an actual person
- Claude Voice: 7.5/10. pretty good, but GPT feels more natural
- Gemini Live: 3/10. still sounds robotic to me, even on the Pro plan. probably one of Gemini's biggest weaknesses
- free ChatGPT users can try the limited Live 1.2 Quip model before subscribing
- only a few days into this setup. will see how it holds up after a few weeks of actual work

### Self-check
- too much checking on my phone. wasted my workout time window, need to get better next time
- last night's screen time: 10h 20m, and IG + Threads were ~4h of it. set a 30 min limit on each, removed both from the home screen
- always bring a peci when i leave the house, or at least a cap. so i'm ready to pray outside / at the masjid

### Workout log goes public
- started posting a daily workout log on my blog. rest days count too
- PR: ring pull-up, 9 reps
- before posting gym photos: check the EXIF, no GPS
- `<img>` width + height have to be the real size. wrong numbers = the browser reserves the wrong box and the page jumps when the photo loads
- check the real size with `file image.webp`, don't guess
- edited a published post? add `Date-updated`

### Who pushes as me
- any tool with push access can commit with my name in the author field. the author field is just text, anyone can type it
- signed commits + a ruleset that requires them = only my key makes a "Verified" commit
- my rule now: AI gives me a patch, i apply and push it myself
- removing something from git history = git filter-repo + force push. painful, so think before the first commit

### Data center noise
- server rooms are loud, but the building holds the sound in
- what neighbors actually hear is the outside gear: cooling units, fans, trafo, diesel gensets (especially during genset tests)
- normal dBA readings undercount low-frequency hum
- if someone corrects me with data, say so in public. that builds credibility, it's not weakness

### small words
- 1st POV = i (my story), 2nd = you (tutorials), 3rd = he/she/they (someone else's story). a blog can mix: "i" for the story, "you" for the steps
- settle in = stay, settle a bill = finish it, settle for = accept less
- LK emiten = laporan keuangan of a listed company. red flag: profit up, operating cash flow negative

## 2026-12-20
### Mister Download Manager on musl
- upstream ships no musl build, so i built it myself from source (Rust, 808 crates, ~19 min with fat LTO)
- `RUSTFLAGS="-C target-feature=-crt-static"`, so it links dynamically against musl instead of going static
- busybox ash has no brace expansion. `install foo.{a,b}` doesn't work, install files one by one
- apk conflict (ada-libs, nodejs vs telegram-desktop) = my repos were still pinned to v3.24 while v3.25 was out. fix `/etc/apk/repositories`, then `apk upgrade --available`
- the yt-dlp it auto-downloads is glibc, so it dies with "no such file or directory". the file exists, the glibc loader doesn't. pointed MDM at `/usr/bin/yt-dlp` from apk instead
- next: upstream issue + PR, then a fork that builds musl releases with Actions

### Merging suckless upstream
- brought my dwm, dmenu and st forks up to upstream (dwm 6.8, dmenu 5.4, st 0.9.3)
- flow: `backup-pre-update` branch, fetch, merge, build, test. never force push
- gotcha: no apostrophes inside the `sh -c '...'` block in `.xinitrc`. one `'` closes the quote early
- sanitize screenshots before posting (AWS IDs, WiFi names)

### GPT 6.3 Astra vs Claude
- got ChatGPT Plus level again, mostly because i was tempted by GPT 6.3 Astra
- my setup there isn't done yet, so it's not a fair fight (?)
- voice mode is really great tho. feels so natural
- haven't really used Dots yet
- still comfortable with Claude: Opus 5.5 + Duet. lots of people say Astra is better, but familiar tools + my own setup > hype
- Duet = repeat/background stuff. normal chat = focused work

### Distro notes
- rolling = always updating (Alpine edge, Debian testing/unstable). point = fixed releases (Alpine stable). Ubuntu has no official rolling branch
- Gentoo compiles from source with USE flags, but it has an official binhost since late 2023, so not everything has to compile anymore
- ChromeOS is built with Portage, Gentoo's package manager
- Waydroid needs Wayland + binder in the kernel. on X11/dwm it runs inside a nested compositor (cage or weston) (?)

### lz1
- Alpine stays the base for now. borrow ideas from Tiny Core, oasis, KISS and ChromeOS, don't fork any of them (?)
- what i like about ChromeOS is how snappy it feels
- possible budget: boot < 10 s, idle RAM < 150 MB, ISO < 300 MB

### Shipped / drafted
- GitHub profile overhaul: new README, bio, pinned repos, cleaned up old repos
- CRC chunk 1 drafted: S3 + CloudFront (OAC) + ACM
- `aws login` needs aws-cli >= 2.32

### Remote IT, Dec 2026
- seniority matters more than the job title
- remote share of software job posts keeps shrinking (30.8% in Aug 2026)

## 2026-12-19
### `su` gave me root with no password
- typed `su` in st and got a root shell instantly. no password asked. thought my opsec was dead
- root cause: root had an empty password (`root:::0:::::` in `/etc/shadow`). probably skipped it during `setup-alpine` (?). busybox `su` doesn't ask when that field is empty
- same hole on the TTY: anyone holding my laptop could log in as root, no `su` needed
- fix: `doas passwd -l root`. `-l` LOCKS root, it doesn't set a password. so `su` now says `Authentication failure`, and that's the point
- admin stuff goes through doas now: `doas <cmd>`, `doas -s`, or `doas su -` for a clean root shell
- 1 credential, no root login, everything in syslog
- check yours: `doas grep '^root:' /etc/shadow`

### Reboot without doas
- `loginctl reboot` / `loginctl poweroff` work as a normal user. elogind + polkit-elogind handle it
- check: `echo $XDG_SESSION_ID`. not empty = good
- no nopass rule in doas.conf needed. i just type it in dmenu

### Crackling audio in my Arch box
- Metrolist in the box crackled on some songs. RAM and CPU had nothing to do with it
- crackle = xrun: the buffer runs dry before it gets refilled
- `pw-top`: ERR kept climbing only on 44100 Hz songs. 48000 Hz songs stayed clean
- bigger buffers (`PULSE_LATENCY_MSEC`, force-quantum 1024) didn't help. forcing the rate to 44100 fixed 44.1k songs but broke the 48k ones
- so the app underruns when the song rate ≠ the PipeWire graph rate
- fix i'm running: `default.clock.allowed-rates = [ 44100 48000 ]` in `~/.config/pipewire/pipewire.conf.d/`, restart PipeWire, the graph follows the song (?)
- lesson: read the numbers first, then touch the buffers

### line breaks in Markdown
- `line\` at the end = `<br>`. i can see it, and editors won't delete it
- 2 trailing spaces also work, but they're invisible. Neovim or a formatter can strip them without me noticing
- new idea = blank line = new paragraph
- `</br>` isn't real HTML, it's `<br>`. browsers silently fix it, that's why i never noticed

### Active Directory
- not "cloud" or "security". it's identity, and both sides touch it
- Azure AD got renamed to Microsoft Entra ID
- identity is the new perimeter
- my order: cloud IAM first (AWS IAM, roles, policies, federation). AD attacks = CTF side quest. Samba AD DC for a FOSS lab

### Health psyops (the documented ones)
- 1960s: the sugar industry paid Harvard researchers, and the blame moved to fat
- spot reduction isn't real. crunches don't burn belly fat
- detox teas, alkaline water = grift
- GMO safety = scientific consensus. ultra-processed food is a different fight, don't bundle them
- 3 questions for any claim: who profits? what's the evidence? is it selling something?

## 2026-12-18
### dmenu can't see inside a box
- apps in my Debian box didn't show up in dmenu
- `dmenu_run` only reads the host `$PATH`. the binary lives in the container, so the host never sees it
- fix, inside the box: `distrobox-export --bin /usr/bin/<app> --export-path ~/.local/bin`. it makes a small wrapper on the host that enters the box for me
- `--app` makes a `.desktop` file instead. dmenu doesn't read those
- `~/.local/bin` has to be in PATH from `~/.profile`, not `.ashrc`. dwm gets its env from login, not from my interactive shell
- stale list? `rm ~/.cache/dmenu_run`
- no more st, distrobox enter, type the app name. 1 dmenu keystroke now

### apt update is not apt install
- `apt update <file>.deb` installs nothing. it only refreshes the package lists
- local file = `apt install ./<file>.deb`. the `./` tells apt it's a file, not a package name

### slstatus WiFi died
- the WiFi signal in my bar broke after kernel 7.3
- workaround: read the signal from `iw dev wlan0 link` with awk. percentage is back
- real fix belongs upstream. maybe my first patch to suckless (?)

### Session cookies are passwords
- most unofficial download CLIs want your login cookie
- that cookie = full access to your account. whoever has it is logged in as you
- read the whole script first, run it in a container, use a throwaway account. leaked? log out of every session

### Hacker News
- Y Combinator (startup accelerator) runs it
- the title opens the external link. the "N comments" link is the actual discussion, that's where the value is
- the domain next to the title tells you where you're going before you click

### FOSS video
- PeerTube = self-hosted, federated YouTube. has live streaming. monetization only through plugins or donation links
- Owncast = self-hosted Twitch, 1 streamer per server

### Friday
- Al-Kahfi: the window runs from Maghrib Thursday to Maghrib Friday. fine to split it into 2 sittings

### Lore
- Dune (1965) came before 40k (1987). the Navigators, the AI ban and the God Emperor all come from Dune
- Warp = Immaterium. same place, different names

## 2026-12-17
### proof for the 12-15 X11 thing
- reproduced it with Metrolist (YouTube Music client, glibc AppImage) in my Arch box
- inside the box: `hostname` = still the old name, `xauth list` = the old name's cookie still sitting there, `xdpyinfo` = `Invalid MIT-MAGIC-COOKIE-1 key`
- so the theory was right, not just "the fix works"
- moved `xhost +si:localuser:$USER` into `.xinitrc` before `exec dwm`, with a comment saying why
- lesson: distrobox boxes don't follow the host when you rename it (?)

### git apply is not a commit
- applied a patch to my site, switched back to main, deleted the branch. the local preview still showed the old look
- `git apply` only touches the working tree. uncommitted changes come with me on `git switch`
- `git branch -D` only deletes the name. the files stay
- `git status` before switching branches. always

### TrackPoint, again
- checked: my stick has no `sensitivity` file in sysfs, the kernel gives me nothing to tune
- so the libinput quirk is the only real knob. goal: hands stay on the laptop, no mouse

### HTTPS is the envelope, not the person
- HTTP = postcard. anyone on the path (café WiFi, ISP, someone ARP spoofing the LAN) can read it, change it, or pretend to be the server
- the padlock = line is encrypted + cert checks out. that's it. phishing sites get free certs too
- try later: `tcpdump -A port 80` vs 443 on my own LAN

### freelance
- fixed price with no maintenance clause = fixing it for free next week
- read the hidden maintenance cost before the budget

### Shipped
- published my original FaustZero.One design system as an AGPL repo, live on design.faustzero.one
- compared it to a stricter, cleaner version. kept mine. it has more soul

## 2026-12-16
### Podman on OpenRC: stale namespace
- distrobox audio died. inside the box `/run/user/1000` was empty and owned by 65534
- root cause: rootless podman's pause process holds 1 mount namespace for every box. it got created before the tmpfs landed on `/run/user/1000`, and OpenRC keeps mounts private, so the box never saw it
- restarting the box does nothing. `podman system migrate` kills the pause process, and the next podman call builds a fresh namespace
- proof trick: compare inodes from both sides. host said 1 (tmpfs root), box said 2234 (the empty dir underneath)

### RustDesk on musl
- RustDesk ships glibc builds only (.deb, .rpm, AppImage). on Alpine it lives in a Debian box
- `startx` from a TTY leaves `XDG_SESSION_TYPE=tty`, so RustDesk says `Unsupported display server tty, x11 expected`
- fix: `export XDG_SESSION_TYPE=x11` in `.xinitrc` before dwm. X was fine the whole time (`DISPLAY=:0`)
- check what the app actually reads before installing a whole display manager

### gh token scopes
- `gh auth refresh -r <scope>` mints a NEW token. the old one stays alive on GitHub until i revoke it
- authorized OAuth Apps shows the combined scopes of every live gh token
- least privilege: add `delete_repo`, run the job, remove it, revoke the old tokens
- bulk delete: dry-run loop first (`echo` only), real loop second

### TrackPoint on the X13
- Elan stick: weak raw signal + conservative libinput defaults = slow cursor
- range: libinput quirk `AttrTrackpointMultiplier` (1.5 to 2.5 for Elan). feel: `AccelProfile adaptive` + `AccelSpeed`
- test live with `xinput set-prop` first, write the config after
- quirks aren't a stable libinput API. recheck after big upgrades

### Publishing
- the original post lives on faustzero.one. cross-post to dev.to with `canonical_url` so my site keeps the SEO credit
- Medium barely shows new accounts, the reach comes from publications. add it after 5-10 posts
- unpaid writing on the CV = Technical Writer (Independent), self-employed. "Writer at dev.to" reads like Forem pays me
- AI-text tells: generic "now that AI..." opener, "X alone isn't enough", lists of 3 abstract nouns, a neat moral at the end, zero specifics. fix: 1 real story or number

### Learning stack
- HTB Academy = main source for Linux, networking, Bash, Python and CPTS. cloud stays on CRC + Cantrill + Skill Builder
- skill assessments without walkthroughs. stuck = break, then retry
- exam method: official practice exam for a raw score, AI turns the weak domains into a study path + quiz, retake. 700+ = ready

### Money & tax
- frugal ≠ cheap. spend low on bloat, high on growth, never cut maintenance (sleep, salat, real food)
- filter: does it make me stronger, keep me running, or just feel good for 20 minutes?
- 0% income tax countries only work if i actually live there. as an Indonesian tax resident my worldwide income gets taxed anyway. so target remote-first companies that pay in USD
- in a lot of APAC the degree is the visa key (e.g. Japan's Engineer visa, Australia's no-degree route needs 8 yrs of experience)

## 2026-12-15
### ssh-agent without systemd
- Git kept asking my passphrase on every push. no agent was holding the key, and on Alpine + OpenRC nothing starts one for me
- fix: `AddKeysToAgent yes` in `~/.ssh/config` + start the agent in `.xinitrc` before dwm. 1 passphrase per X session
- tmux panes only see the agent if the tmux server started after it
- still keep the passphrase on the key. agent = same speed, and the key stays protected

### X11 auth in distrobox
- GUI app in my box died with `Invalid MIT-MAGIC-COOKIE-1 key`. the dbus and Fontconfig errors around it were just noise
- root cause: i renamed my laptop. the box kept the old hostname and sent a stale cookie from `~/.Xauthority`
- fix: `xhost +si:localuser:$USER`. only my user gets in. plain `xhost +` opens X to everyone
- the cookie hex is a session key. never paste it anywhere

### Bluetooth on Alpine
- `a2dp-sink profile connect failed: Protocol not available` = PipeWire's Bluetooth module wasn't loaded. i installed it while PipeWire was already running
- a reboot fixed it. log timestamps showed `ControllerMode = bredr` did nothing, and it kills Bluetooth LE too, so revert it
- 2 changes before 1 fix? the log timestamps tell which one actually worked
- `bluetuith` > `bluetoothctl`. same job, no scan spam

### How storage holds a bit
- HDD: the write head flips the magnetic direction of grains on the platter
- NAND: high voltage pushes electrons through an oxide layer into a trap. trapped = 0, empty = 1
- NAND erases a whole block at once, so the SSD writes somewhere new and cleans up later (GC + TRIM). run `fstrim -av` once in a while
- every program/erase cycle wears the oxide. more bits per cell = fewer cycles (SLC ~100k, QLC ~1k)
- DRAM leaks in milliseconds, gets refreshed about every 64 ms, and loses everything without power

### Telegram + privacy
- slow uploads on a free account = server-side throttle after the monthly quota, or the app transcoding the video first. send as File to skip the compression
- speedtest uses many parallel connections, Telegram uploads to 1 data center. a good speedtest says nothing about Telegram speed
- cloud chats aren't E2E
- architecture > jurisdiction: an app that stores no user ID has nothing to hand over (SimpleX Chat would be the best for "the Most Private Chat App" as i ever known at this day written)

### Workspace
- correction to 12-09: warm light (2700-3000K) relaxes me. for focus the desk needs neutral 4000-5000K. warm stays for ambience and night
- command position: desk off the wall, back to the corner, eyes on the door. my brain stops checking behind me
- light my face from the front, or i look dark on camera
- fix the damp spot on the ceiling first, aesthetics later

### Minimum dose
- bad day = 1 Duolingo lesson + 1 IELTS cue card out loud. never zero, no guilt
- book IELTS after 2 Sunday mocks in a row hit 7.5. let the mock scores pick the date

## 2026-12-14
### Certs: proof vs paper
- BNSP = proof of compliance, not skill. good for gov/BUMN/tenders, but remote/global recruiters don't even read it
- Anthropic Academy teaches Claude stuff (AI fluency, API, Claude Code, MCP), not Linux/Bash/networking. my real fundamentals = HTB Academy + building CRC
- Google/IBM cyber certs: low weight for recruiters, but some can count as transfer credit later. so the value depends on where i use them (?)
- cert freeze still ON. shipped projects > badges

### LinkedIn hygiene
- cert link: use the Credly URL (one click verify) + put the AWS validation number in Credential ID. 2 ways to verify
- Duolingo Score ≠ Duolingo English Test (DET), not the same thing. app mapping: 60-79 early B1, 100-114 early B2, 115-129 high B2
- my 60 was low because i wasn't grinding. did the Jump here tests and it went to 121 in ~40 min
- Malay goes on LinkedIn at my real level. overclaim 1 skill and recruiters start doubting the rest
- false friends ID vs MY (same word, different meaning): kereta = car, percuma = free, seronok = fun, budak = kid

### Git storage limits
- GitHub: warning at 50 MiB per file, hard block at 100 MiB, keep the repo under 1 GB
- Codeberg: 750 MiB of git storage per account, not per repo. over quota = every push blocked, even history rewrites. clean up before hitting it
- simple rule: git for text, releases for binaries

## 2026-12-13
### From Repo to Reputation (webinar notes)
- joined Webinar Series #147 "Programmer Ngonten" tonight
- the loop: need experience to get a job, need a job to get experience
- public OSS contributions get noticed more. a merged PR means someone you can't fake reviewed your code
- personal projects count, as long as i can defend the skill behind them in an interview
- a portfolio won't beat the ATS filter, but it works in front of a human. so meet more humans than filters
- things like "Linux kernel" is endgame, not step one. start with Alpine aports: my daily driver, real review, my niche
- freelance 2019–2022 is real experience. frame it, don't hide it
- tomorrow: find 1 outdated package or newcomer issue in aports before Dzuhur

## 2026-12-12
- if i can **Breathe** i can **Think**
- if i can Think i can **Win**

## 2026-12-11
### Time anchoring & place anchoring
- time anchoring: tie a task to a fixed point in the day, not to an hour count
- "before Dzuhur" hits harder than "within 4 hours". 5 prayers = 5 built-in checkpoints every day
- place anchoring: tie a mode to a place, so arriving there = switching on
- gym = train. masjid = reset. café = solo focus
- bed should be for sleep only, no scrolling (?)
- stack both: same place + same time = no willpower needed to start
- formula: after [prayer], at [place], i do [one small task]
- e.g. after Ashar, at my desk: 1 TIL commit

## 2026-12-10
### 11-point list for why you might feel “down”:
- missing Fajr
- no Qur’an
- no dhikr
- no sunlight
- bad sleep
- no walks
- processed food
- doom-scrolling on your phone
- isolation from your loved ones
- not keeping good company
- zero purpose beyond this Dunya

## 2026-12-09
- i need to optimize my circadian rhythm
- should i fix this "night owl" tho (?)
- forcing myself to get some sunlight in the morning could work to start the momentum engine earlier
- warm light (yellow) is much better for deep focus study / work than white "normal" light
- the time is ticking, it's getting closer and closer
- Armoured in Faith, Shield by Devotion, Armed with purity of Purpose

## 2026-12-08
- i write this at 23:28 (UTC+7)
- started learning German on Duolingo. getting addicted; activated the 7-day Super trial today
- need to prepare for IELTS
- context switching: German feels fun, but IELTS is the priority (exam is closer, even if not that close)
- i've got to revive The Engine ASAP
- tomorrow: wakeup at 03.45; 30 Push Ups; Wudhu; Tahajjud; Fajr at Masjid; 10k steps

Keep Moving Forward
