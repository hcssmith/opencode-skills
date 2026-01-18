---
name: nvim-path-config
description: Create or update .nvim.lua with vim.opt.path and vim.opt.wildignore configuration for project navigation, excluding .gitignore directories
license: MIT
compatibility: opencode
---

## What I Do

Generate `.nvim.lua` configuration that sets `vim.opt.path` and `vim.opt.wildignore` for efficient project navigation in Neovim. The configuration:
- Scans project recursively for directories containing source code files
- Excludes directories listed in `.gitignore`
- Configures `vim.opt.path` for `:find` and related commands
- Configures `vim.opt.wildignore` to exclude ignored directories from wildmenu completion
- Appends patterns to `.nvim.lua` (creates if missing)
- Uses sensible defaults for source code file extensions

## When to Use Me

Use this when setting up Neovim for a new project or when you want:
- `:find` and related commands to search only in relevant directories without traversing build artifacts and ignored folders
- Wildmenu tab completion to exclude ignored directories from file listings
- Improved command-line efficiency by filtering out build artifacts and ignored paths

## How I Work

### 1. Determine Project Context

First, identify the project:
- Use the current working directory as the starting point
- Walk up the directory tree to find the git repository root (check for `.git` directory)
- If not in a git repository, use current working directory as project root

### 2. Parse .gitignore

Read `.gitignore` from project root and extract directory ignore patterns:

**Pattern types to extract:**
- Explicit directories: `bin/`, `obj/`, `node_modules/`
- Wildcard directories: `**/node_modules/*`, `**/[Pp]ackages/*`
- Case-insensitive: `[Dd]ebug/`, `[Rr]elease/`, `[Bb]in/`, `[Oo]bj/`
- Build directories: `dist/`, `build/`, `.vs/`, `.idea/`

**Skip these lines:**
- Comments (starting with `#`)
- Blank lines
- File-only patterns (e.g., `*.log`, `*.db`)

**Normalize patterns:**
- Remove trailing `/` for matching
- Convert character classes to regex-friendly format
- Store for later directory matching

### 3. Define Default Source Extensions

Start with these default extensions:

**Programming languages:**
- `.cs`, `.py`, `.js`, `.ts`, `.jsx`, `.tsx`, `.go`, `.rs`, `.java`
- `.c`, `.cpp`, `.h`, `.hpp`, `.cc`, `.cxx`
- `.rb`, `.php`, `.swift`, `.kt`, `.scala`, `.dart`
- `.lua`, `.sh`, `.ps1`, `.bash`, `.zsh`

**Config and build files:**
- `.json`, `.yaml`, `.yml`, `.toml`, `.ini`, `.cfg`, `.conf`
- `.xml`, `.gradle`, `.properties`
- `.csproj`, `.sln`, `.vcxproj`, `.pro`, `.xcodeproj` (directory)
- `package.json`, `Cargo.toml`, `go.mod`, `pom.xml`

**Templates and markup:**
- `.html`, `.htm`, `.css`, `.scss`, `.sass`, `.less`
- `.md`, `.rst`, `.txt`

### 3.5. Generate Wildignore Patterns

Convert .gitignore directory patterns to wildignore format for wildmenu completion:

**Pattern conversion rules:**
- `bin/` → `*/bin/*`, `*/bin/**`
- `obj/` → `*/obj/*`, `*/obj/**`
- `.vs/` → `*/.vs/*`, `*/.vs/**`
- `node_modules/` → `*/node_modules/*`, `*/node_modules/**`
- `**/[Dd]ist/*` → `*/[Dd]ist/*`, `*/[Dd]ist/**`

**Pattern format:**
- All patterns start with `*/` to match any parent directory
- Include both `/*` (direct children) and `/**` (recursive)
- Preserve character classes like `[Bb]in`, `[Dd]ebug`
- Skip file-only patterns (e.g., `*.log`, `*.db`)

**Example output:**
```lua
vim.opt.wildignore:append({
  "*/obj/*",
  "*/obj/**",
  "*/bin/*",
  "*/bin/**",
  "*/.git/*",
  "*/.git/**",
  "*/.vs/*",
  "*/.vs/**",
  "*/node_modules/*",
  "*/node_modules/**",
})
```

**Special cases:**
- If no .gitignore exists, still include common patterns (`.git`, `node_modules`)
- Always include `*/.git/*` and `*/.git/**` patterns
- Sort patterns alphabetically for readability

### 4. Ask User for Additional Extensions

Present the default list and ask:

```
Default source code extensions:
.cs, .py, .js, .ts, .jsx, .tsx, .go, .rs, .java, .c, .cpp, .h, .hpp,
.rb, .php, .swift, .kt, .scala, .dart, .lua, .sh, .ps1, .bash, .zsh,
.json, .yaml, .yml, .toml, .ini, .cfg, .conf, .xml, .gradle,
.properties, .csproj, .sln, .vcxproj, package.json, Cargo.toml, go.mod,
pom.xml, .html, .htm, .css, .scss, .sass, .less, .md, .rst, .txt

Any additional file extensions to consider as source code?
(Enter comma-separated extensions like ".vb,.f90,.sql", or press Enter to use defaults)
```

Merge the user's extensions with the defaults (avoid duplicates).

### 5. Recursively Scan for Source Directories

**Algorithm:**
1. Start at project root
2. For each directory (including root):
   - Check if it matches any .gitignore pattern:
     - Exact match: directory name matches pattern
     - Parent match: any parent directory matches pattern
     - Wildcard match: pattern with `*` or `**` matches path
   - If ignored, skip this directory and all subdirectories
   - If not ignored:
     - Scan files in this directory (not subdirectories yet)
     - Check if any file has a source code extension
     - If yes, add to source directories list
   - Recursively process subdirectories (respect recursion limit)

**Recursion limit:** 10 levels deep (configurable if needed)

**Skip these directories:**
- Hidden directories starting with `.` (except special cases)
- Symlinks to avoid infinite loops
- Already visited directories (track with absolute paths)

**Pattern matching rules:**
- `[Bb]in` → matches "bin", "Bin", "BIN"
- `**/node_modules/*` → matches any path containing "node_modules"
- `dist/` → matches "dist" directory
- `*.log` → skip (file-only, not a directory pattern)

### 6. Generate Vim Configuration

**For vim.opt.path:**

For each source directory found:

**Calculate relative paths from project root**
- If directory is `/src/statusbar3/Blocks`, relative path is `Blocks`
- If directory is `/src/statusbar3/Services/Logging`, relative path is `Services/Logging`

**Add patterns for each directory:**
- Direct pattern: `dirname` or `dirname/subdir`
- Recursive pattern: `dirname/**` or `dirname/subdir/**`

**Special cases:**
- Always include `.` and `./**` for current directory
- If no source directories found, only include `.` and `./**`
- Sort paths alphabetically for readability

**For vim.opt.wildignore:**

Use patterns generated from .gitignore in step 3.5.

**Example output:**
```lua
-- Auto-generated by nvim-path-config skill
-- Source code directories for :find and related commands
vim.opt.path:append({
  ".",
  "./**",
  "Blocks",
  "Blocks/**",
  "Services",
  "Services/**",
  "Services/Logging",
  "Services/Logging/**",
  "X11",
  "X11/**"
})

-- Wildignore patterns to exclude from wildmenu completion
vim.opt.wildignore:append({
  "*/obj/*",
  "*/obj/**",
  "*/bin/*",
  "*/bin/**",
  "*/.git/*",
  "*/.git/**",
  "*/.vs/*",
  "*/.vs/**",
})
```

### 7. Write to .nvim.lua

**Determine file location:**
- Project root directory (where `.git` is located or current directory)

**Check if file exists:**
- If missing: create new file with just the vim configuration
- If exists: read current content and append to the end

**Append logic:**
```lua
-- Auto-generated by nvim-path-config skill
-- Source code directories for :find and related commands
vim.opt.path:append({
  ".",
  "./**",
  -- ... more patterns
})

-- Wildignore patterns to exclude from wildmenu completion
vim.opt.wildignore:append({
  "*/obj/*",
  "*/obj/**",
  "*/bin/*",
  "*/bin/**",
  -- ... more patterns
})
```

**Preserve existing content:**
- Don't modify any existing lines
- Add a blank line before appending if file doesn't end with newline

### 8. Report to User

After completion, report:

```
✅ .nvim.lua configuration updated

Source directories added (N total):
- Blocks
- Services
- Services/Logging
- X11

Ignored directories (from .gitignore):
- bin
- obj
- .vs
- node_modules

Wildignore patterns added (N total):
- */bin/*, */bin/**
- */obj/*, */obj/**
- */.git/*, */.git/**
- */.vs/*, */.vs/**

Source code extensions used:
.cs, .py, .js, .ts, ... (total: 35)

Configuration appended to: /path/to/project/.nvim.lua
```

### Tools to Use

- **Bash**: Run file system commands, `find`, test patterns
- **Read**: Read .gitignore and existing .nvim.lua
- **Write**: Create or update .nvim.lua
- **Glob/Grep**: Find files with specific extensions
- **Question**: Ask user for additional extensions

- Note: wildignore patterns improve command-line tab completion by excluding build artifacts and ignored directories

### Important Notes

- **Never modify** the user's existing .nvim.lua content, only append
- **Always confirm** with the user before writing the file
- **Show summary** of what will be added before proceeding
- **Handle errors** gracefully (missing .gitignore, no source files, etc.)
- **Respect recursion limit** to avoid infinite loops in large projects
- **Case-sensitive matching** for extensions but case-insensitive for directory patterns from .gitignore

### Example Usage Flow

1. Agent loads skill: `skill({ name: "nvim-path-config" })`
2. Agent determines project root (e.g., `/src/statusbar3`)
3. Agent reads .gitignore and identifies ignore patterns
4. Agent generates wildignore patterns from .gitignore
5. Agent presents default extensions to user
6. User adds extensions: `.fs,.fsi,.fsx`
7. Agent scans project and finds:
    - Source dirs: Blocks, Services, X11, .
    - Ignored dirs: bin, obj, .vs
8. Agent shows summary and asks for confirmation
9. User confirms
10. Agent creates/updates .nvim.lua with path and wildignore configuration
11. Agent reports completion

### Troubleshooting

**If .gitignore doesn't exist:**
- Scan all directories (no exclusions)
- Warn user that no .gitignore was found

**If no source files found:**
- Ask user if they want to add specific directories manually
- Or proceed with only `.` and `./**` patterns

**If project is very large:**
- Use efficient file scanning (avoid reading entire directory trees)
- Set recursion limit to 10 levels
- Use `find` command for batch file extension checking

**If .nvim.lua already has path settings:**
- Still append to the end (vim will handle duplicates gracefully)
- Don't try to merge or deduplicate existing settings

**If wildmenu is not ignoring directories:**
- Ensure `vim.opt.wildignore` is set before using tab completion
- Check that patterns use the correct format: `*/dirname/*` and `*/dirname/**`
- Wildignore takes effect for new command-line completions
