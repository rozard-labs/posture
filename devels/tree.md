├── .github
│   └── workflows
│       └── dispatch-org-b.yml            # [Non-Kurosh] Triggers build pipeline on ORG-B on changes
├── .gitignore                            # [Non-Kurosh] Git ignore rules (excludes temp/build artifacts)
├── .pages.yml                            # [Non-Kurosh] Self-hosted Pages CMS config (targets marker/ & fonder/media/)
├── LICENSE                               # [Non-Kurosh] Repository license
├── README.md                             # [Non-Kurosh] Repository documentation
├── fonder                                # [Kurosh: staticDir / mount -> fonder] (CMS media & static assets)
│   ├── datum
│   │   └── .gitkeep                      # [Kurosh: static/datum/.gitkeep]
│   └── media
│       ├── audio                         # [Kurosh: static/media/audio] (keep files lightweight in Git)
│       └── image                         # [Kurosh: static/media/image] (primary Pages CMS image uploads)
├── marker                                # [Kurosh: contentDir -> marker] (all Kurosh Markdown content)
│   ├── _index.md                         # [Kurosh: content/_index.md]
│   ├── about.md                          # [Kurosh: content/about.md]
│   ├── contact.md                        # [Kurosh: content/contact.md]
│   ├── course                            # [Kurosh: content/course]
│   │   └── course-1
│   │       ├── _index.md
│   │       ├── session-01
│   │       │   ├── _index.md
│   │       │   ├── assignee
│   │       │   │   ├── _index.md
│   │       │   │   ├── assignee-1.md
│   │       │   │   └── assignee-2.md
│   │       │   ├── module
│   │       │   │   ├── _index.md
│   │       │   │   └── training-2.md
│   │       │   └── training
│   │       │       ├── _index.md
│   │       │       └── training-1.md
│   │       ├── session-02
│   │       │   └── _index.md
│   │       └── session-03
│   │           └── _index.md
│   ├── events                            # [Kurosh: content/events]
│   │   ├── _index.md
│   │   └── 2006
│   │       ├── _index.md
│   │       └── 01
│   │           ├── _index.md
│   │           └── event-01
│   │               ├── _index.md
│   │               ├── attendee.md
│   │               ├── certificate-1.md
│   │               └── certificate-2.md
│   ├── history                           # [Kurosh: content/history]
│   │   └── _index.md
│   ├── latest                            # [Kurosh: content/latest]
│   │   ├── _index.md
│   │   └── 2026
│   │       ├── _index.md
│   │       ├── 01
│   │       │   ├── _index.md
│   │       │   └── news-01.md
│   │       └── 02
│   │           ├── _index.md
│   │           └── news-01.md
│   ├── packs                             # [Kurosh: content/packs] (sharded per initial letter)
│   │   ├── _index.md
│   │   ├── auxiler                       # [Kurosh: content/packs/auxiler] (derived from auxile.db, no re-compile)
│   │   │   ├── _index.md
│   │   │   └── h
│   │   │       ├── _index.md
│   │   │       └── hyprland
│   │   │           ├── _index.md
│   │   │           ├── docs
│   │   │           │   ├── _index.md
│   │   │           │   ├── 01-docs.md
│   │   │           │   └── 02-docs.md
│   │   │           └── man               # [Kurosh: auto-generated manpages on ORG-B; avoid manual CMS edits]
│   │   │               └── _index.md
│   │   ├── based                         # [Kurosh: content/packs/based] (system packages built via packer/)
│   │   │   ├── _index.md
│   │   │   └── n
│   │   │       ├── _index.md
│   │   │       └── noctaia
│   │   │           ├── _index.md
│   │   │           ├── docs
│   │   │           │   ├── _index.md
│   │   │           │   ├── 01-docs.md
│   │   │           │   └── 02-docs.md
│   │   │           └── man               # [Kurosh: auto-generated manpages on ORG-B; avoid manual CMS edits]
│   │   │               └── _index.md
│   │   └── corest                        # [Kurosh: content/packs/corest] (derived from corest.db, no re-compile)
│   │       ├── _index.md
│   │       └── a
│   │           ├── _index.md
│   │           └── acl
│   │               ├── _index.md
│   │               ├── docs
│   │               │   ├── _index.md
│   │               │   ├── 01-docs.md
│   │               │   └── 02-docs.md
│   │               └── man               # [Kurosh: auto-generated manpages on ORG-B; avoid manual CMS edits]
│   │                   └── _index.md
│   └── release                           # [Kurosh: rolling release chapters instead of fixed versions]
│       ├── _index.md
│       ├── release-chapter-01.md
│       └── release-chapter-02.md
├── packer                                # [Non-Kurosh] Package build sources (PKGBUILD, patch, .SRCINFO)
│   └── p
│       ├── package-a
│       │   ├── .SRCINFO
│       │   ├── 001-local.patch
│       │   └── PKGBUILD
│       └── package-b
│           ├── .SRCINFO
│           ├── 001-local.patch
│           └── PKGBUILD
├── socials                               # [Non-Kurosh] Social media scheduling & queue payloads
│   ├── pooler                            # Scheduled items already set on target platforms
│   │   └── 01-02-2026.json
│   └── queue                             # Items queued to be processed/scheduled/published per platform
│       ├── instagram.json
│       └── tiktok.json
└── source                                # [Non-Kurosh] Package lists & source databases (synced/read by ORG-B)
    ├── auxile.db
    ├── based.txt
    ├── blocks.txt
    └── corest.db