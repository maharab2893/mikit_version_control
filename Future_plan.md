mikit/
├── .github/                      # CI build, sanitizer checks, test workflows
│   └── workflows/
│       └── ci.yml
│
├── include/                      # Header files (.h / .hpp)
│   └── mikit/
│       ├── core/
│       │   ├── hash.h            # SHA-1 / SHA-256 hashing functions
│       │   ├── compress.h        # zlib compress / decompress helpers
│       │   └── fs.h              # Path handling, atomic write, file I/O
│       ├── store/
│       │   ├── object.h          # Blob, tree, commit encode/decode
│       │   ├── odb.h             # Object database (.mikit/objects/)
│       │   ├── index.h           # Staging area / index read/write
│       │   └── refs.h            # HEAD, branches, tags
│       ├── ops/
│       │   ├── status.h          # Working tree vs index vs HEAD
│       │   ├── diff.h            # Tree & line diffing
│       │   ├── merge.h           # Merge base (LCA) & 3-way merge
│       │   └── checkout.h        # Restore files & update HEAD/index
│       ├── cli/
│       │   └── commands.h        # Subcommand dispatch & flags
│       └── mikit.h               # Main header entry point
│
├── src/                          # Implementation files (.c / .cpp)
│   ├── main.c / main.cpp
│   ├── core/
│   │   ├── hash.c / hash.cpp
│   │   ├── compress.c / compress.cpp
│   │   └── fs.c / fs.cpp
│   ├── store/
│   │   ├── object.c / object.cpp
│   │   ├── odb.c / odb.cpp
│   │   ├── index.c / index.cpp
│   │   └── refs.c / refs.cpp
│   ├── ops/
│   │   ├── status.c / status.cpp
│   │   ├── diff.c / diff.cpp
│   │   ├── merge.c / merge.cpp
│   │   └── checkout.c / checkout.cpp
│   └── cli/
│       ├── cmd_init.c / cmd_init.cpp
│       ├── cmd_add.c / cmd_add.cpp
│       ├── cmd_commit.c / cmd_commit.cpp
│       ├── cmd_status.c / cmd_status.cpp
│       ├── cmd_log.c / cmd_log.cpp
│       ├── cmd_branch.c / cmd_branch.cpp
│       ├── cmd_checkout.c / cmd_checkout.cpp
│       ├── cmd_diff.c / cmd_diff.cpp
│       └── cmd_merge.c / cmd_merge.cpp
│
├── third_party/                  # Custom downloaded / vendored libraries (e.g., zlib)
│   └── zlib/
│       ├── zlib.h
│       └── zconf.h
│
├── tests/
│   ├── unit/                     # Unit tests for hash, objects, index, diff, merge
│   ├── integration/              # CLI tests on temporary .mikit repositories
│   └── fixtures/                 # Sample files & merge conflict test cases
│
├── docs/
│   ├── format-spec.md            # Object, index, and ref layout specification
│   └── architecture.md           # Layer responsibilities & data flow
│
├── build/                        # Object files (.o) & compiled mikit binary (gitignored)
├── Makefile
├── .gitignore
└── README.md
