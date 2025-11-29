# PostgreSQL to SQLite Migration for data-peek

**tl;dr:** Transform data-peek from PostgreSQL client to SQLite viewer. Phase 1 MVP: read-only viewing of `data/wibwobworld.sqlite` with basic schema/table display. Phase 2: query execution. Phase 3: editing/multi-file support.

**Status:** ✅ **MVP COMPLETE** (commit b04949e)

---

## What Works in SQLite Mode

✅ **Working:**
- File-based connections via native file picker
- Schema browsing (tables, views, columns)
- Table data viewing with pagination
- Foreign key detection and display
- Index information
- Primary key identification
- Type affinity mapping (SQLite → display types)
- Transaction support (for future write operations)
- EXPLAIN QUERY PLAN analysis

❌ **Not Yet Implemented (Deferred to v2/v3):**
- Query editor / custom SQL execution
- Inline editing (INSERT/UPDATE/DELETE)
- Multiple simultaneous connections
- ERD diagram generation
- Export functionality
- Schema modification tools
- Sequences (N/A for SQLite)
- Custom types/enums (N/A for SQLite)

---

## Context

data-peek is currently an Electron-based PostgreSQL desktop client with:
- **DB Driver**: `pg` package for PostgreSQL connections
- **Architecture**: IPC-based (main process handles DB, renderer handles UI)
- **Features**: Schema browsing, query execution, inline editing, ERD diagrams
- **Tech**: React, TypeScript, Zustand, Monaco editor, TanStack Table

**Goal**: Migrate to SQLite support to enable viewing of local `.sqlite` files, starting with `data/wibwobworld.sqlite`.

---

## Phase 1: Codebase Analysis ✓

### Key Findings

**EXCELLENT NEWS**: The app already has a **DatabaseAdapter pattern** that supports multiple database types!

**Current Architecture:**
- `apps/desktop/src/main/db-adapter.ts` - Adapter interface & factory
- `apps/desktop/src/main/adapters/postgres-adapter.ts` - PostgreSQL implementation (667 lines)
- `apps/desktop/src/main/adapters/mysql-adapter.ts` - MySQL implementation
- SQLite stub exists but points to PostgresAdapter as placeholder (line 78)

**What's Already Done:**
- [x] IPC handlers are completely database-agnostic
- [x] SQL builders (`sql-builder.ts`, `ddl-builder.ts`) already support SQLite dialect
- [x] `better-sqlite3` is already installed (v12.4.6)
- [x] Shared types are database-agnostic
- [x] Frontend stores don't need changes

**What Needs Implementation:**
- [x] Create `apps/desktop/src/main/adapters/sqlite-adapter.ts` (485 lines)
- [x] Update connection UI for file path selection
- [x] Update `ConnectionConfig` type (add optional `filePath` field)
- [x] Update adapter factory to use new SQLite adapter
- [x] Add file dialog IPC handler
- [x] Fix console.log EPIPE errors

### SQLite-Specific Requirements

**Schema Introspection:**
```sql
-- Tables
SELECT name, type FROM sqlite_master WHERE type IN ('table', 'view')

-- Columns
PRAGMA table_info(table_name)

-- Foreign keys
PRAGMA foreign_key_list(table_name)

-- Indexes
PRAGMA index_list(table_name)
```

**Key Differences from PostgreSQL:**
| Aspect | PostgreSQL | SQLite |
|--------|-----------|--------|
| Connection | Network (pg.Client) | File path (better-sqlite3) |
| API | Async (Promises) | Sync (wrap in Promise) |
| Schemas | Multiple schemas | Single 'main' schema |
| System Tables | `information_schema` | `sqlite_master` + `PRAGMA` |
| Placeholders | `$1, $2` | `?` (already handled!) |
| Types | Rich OID types | 5 affinities (TEXT, INTEGER, REAL, BLOB, NUMERIC) |

---

## Phase 2: MVP Definition (v1.0)

### Scope: Read-Only SQLite File Viewer

**Goal**: Open `data/wibwobworld.sqlite` and display its contents without editing capabilities.

### Core Requirements

**1. Connection Management**
- Replace PostgreSQL connection config with file path selector
- Add file picker UI to browse for `.sqlite` files
- Validate file is valid SQLite database
- Store recent files list (replace connection list)

**2. Schema Introspection**
- Replace PostgreSQL schema queries with SQLite equivalents:
  ```sql
  -- Tables
  SELECT name FROM sqlite_master WHERE type='table'

  -- Columns
  PRAGMA table_info(table_name)

  -- Indexes
  SELECT name FROM sqlite_master WHERE type='index' AND tbl_name=?
  ```
- Display schema tree (databases → tables → columns)
- Show basic column metadata (name, type, nullable, primary key)

**3. Table Data Viewing**
- Execute `SELECT * FROM table_name LIMIT 1000`
- Display results in TanStack Table
- Show row count for each table
- Basic pagination (LIMIT/OFFSET)

**4. Database Driver Integration**
- Replace `pg` with `better-sqlite3` in main process
- Update IPC handlers for synchronous SQLite API
- Handle file path instead of host/port/database

### Technical Changes Required

**Main Process (`src/main/`)**
```typescript
// Replace
import { Pool } from 'pg'

// With
import Database from 'better-sqlite3'

// Connection pattern change
const db = new Database('/path/to/file.sqlite', { readonly: true })
```

**IPC Types (`packages/shared/`)**
```typescript
// Old
interface ConnectionConfig {
  host: string
  port: number
  database: string
  user: string
  password: string
}

// New (MVP)
interface ConnectionConfig {
  filePath: string
  displayName?: string
}
```

### Out of Scope (MVP)
- Query editor / custom SQL execution
- Inline editing (INSERT/UPDATE/DELETE)
- ERD diagram generation
- Multiple simultaneous file connections
- Write mode / database modifications
- Export functionality
- EXPLAIN plans

### Success Criteria

**Functional**
- [ ] Can open `data/wibwobworld.sqlite` via file picker
- [ ] Displays all tables in schema tree
- [ ] Can click table to view rows in main grid
- [ ] Shows accurate column names and types
- [ ] Handles tables with 0 rows gracefully
- [ ] Displays row count per table

**Technical**
- [ ] No PostgreSQL dependencies remain in MVP code path
- [ ] All TypeScript type checks pass
- [ ] No console errors when viewing sample database
- [ ] App builds successfully for current platform

**Testing Verification**
```bash
# Manual test checklist
1. pnpm dev
2. File → Open Database → select data/wibwobworld.sqlite
3. Verify schema tree populates
4. Click first table → verify data loads
5. Click table with >1000 rows → verify pagination
6. Click empty table → verify graceful empty state
7. Close database → verify clean disconnect
8. Reopen database → verify recent files list
```

---

## Phase 3: v2.0 Features (Post-MVP)

### Query Execution
- Enable Monaco editor for custom SQL queries
- Execute SELECT statements
- Display query results in results grid
- Query history persistence
- Syntax highlighting for SQLite dialect

### Enhanced Schema Browsing
- Foreign key relationships display
- Trigger information
- View definitions
- Full-text search table detection

### Export Capabilities
- Export query results to CSV/JSON
- Export table data
- Copy as INSERT statements

### UX Improvements
- Drag-and-drop `.sqlite` file to open
- Multiple file tabs (switch between databases)
- Quick table search/filter
- Column sorting in schema tree

---

## Phase 4: v3.0 Features (Nice-to-Have)

### Write Operations
- Enable write mode toggle (remove `readonly: true`)
- Inline cell editing with `sql-builder.ts` updates
- INSERT/UPDATE/DELETE support
- Transaction management
- Conflict resolution for UNIQUE constraints

### Advanced Features
- ERD diagram generation for SQLite schemas
- EXPLAIN QUERY PLAN visualization
- VACUUM and ANALYZE operations
- WAL mode management
- Attach additional databases
- PRAGMA configuration UI

### Developer Features
- SQL formatter (already have formatting lib?)
- Query performance metrics
- Index usage analysis
- Schema diff between files

---

## Migration Strategy

### Step-by-Step Implementation Plan

**Step 1: Driver Replacement**
1. Audit all uses of `pg` package in `src/main/`
2. Install `better-sqlite3` (already in deps?)
3. Create abstraction layer or replace direct calls
4. Update IPC handlers to use synchronous SQLite API

**Step 2: Schema Queries**
1. Identify all PostgreSQL system catalog queries
2. Write SQLite equivalents using `sqlite_master` and `PRAGMA`
3. Update schema parsing logic for SQLite metadata format
4. Test with `data/wibwobworld.sqlite`

**Step 3: Connection UI**
1. Simplify connection form to file path only
2. Add native file picker via Electron dialog
3. Update connection store to handle file paths
4. Remove authentication fields

**Step 4: Type System**
1. Update `packages/shared/src/index.ts` connection types
2. Ensure IPC contract matches new SQLite patterns
3. Fix TypeScript errors in renderer

**Step 5: Testing**
1. Create test checklist (see Success Criteria above)
2. Manually verify each criterion
3. Test with multiple SQLite files (edge cases)
4. Document any limitations discovered

**Step 6: Cleanup**
1. Remove unused PostgreSQL code paths
2. Update package.json (remove `pg` if unused)
3. Update README/docs to reflect SQLite support
4. Consider renaming from "PostgreSQL client" to "SQLite viewer"

### Deferred Complexity Decisions
- **Multi-database support**: MVP only handles one file at a time
- **Write mode**: All operations are read-only in MVP
- **Data type mapping**: Use SQLite's native type affinity, don't over-engineer
- **Query validation**: No SQL parsing in MVP, rely on SQLite errors
- **Encryption**: Defer SQLCipher support to v3+

---

## Technical Considerations

### PostgreSQL vs SQLite Differences

| Area | PostgreSQL | SQLite | Impact |
|------|-----------|---------|---------|
| **Connection** | Network (host/port) | File path | Medium - UI/config change |
| **Schema Query** | `information_schema` | `sqlite_master` + `PRAGMA` | High - core queries rewrite |
| **API Style** | Async (promises) | Sync (blocking) | High - IPC handler refactor |
| **Data Types** | Rich types | Type affinity | Low - mostly display logic |
| **RETURNING** | Supported | Not in older SQLite | Low - MVP has no writes |
| **Multiple DBs** | Schemas in one connection | Separate files | Low - MVP single file only |

### Risk Mitigation
- **Blocking I/O**: SQLite is synchronous, but Electron main process can handle it. Defer to worker threads if performance issues arise (v3).
- **File Locking**: Open in `readonly` mode for MVP to avoid lock conflicts.
- **Large Files**: Test with large databases in v2. Add streaming/chunking if needed.
- **Corrupted Files**: Add try/catch with user-friendly error messages.

---

## Acceptance Criteria (MVP)

### Must Have
- [x] Codebase exploration complete (PostgreSQL touchpoints documented)
- [x] Architecture analysis complete (adapter pattern confirmed)
- [x] `sqlite-adapter.ts` implemented with all required methods
- [x] `data/wibwobworld.sqlite` opens without errors
- [x] All tables visible in sidebar schema tree
- [x] Clicking table displays rows in grid
- [x] Column metadata (name, type) displayed correctly
- [x] Connection UI supports file path selection
- [x] App builds and runs via `pnpm dev`
- [x] Fixed EPIPE logging errors in main process

### Quality Gates
- Zero TypeScript errors
- No runtime errors in console for happy path
- File picker works on current platform (macOS)
- Recent files persist between app restarts

### Out of Scope (Explicitly Deferred)
- Query editor functionality
- Editing table data
- Creating/modifying schema
- Multiple file support
- Windows/Linux file picker testing
- Export features
- ERD diagrams

---

## Open Questions

1. **Is `better-sqlite3` already installed?** Check `package.json` (mentioned for local storage).
2. **What's the current local storage mechanism?** If already using SQLite for app data, can reuse patterns.
3. **Should we keep PostgreSQL support?** Or full replacement? (Assume replacement for now based on request.)
4. **File extension handling**: Support `.db`, `.sqlite3`, `.db3` or just `.sqlite`?

---

## Next Actions

1. **Research phase**: Explore codebase using grep/glob for:
   - All `pg` imports
   - IPC handler definitions
   - Schema query SQL strings
   - Connection config usage
2. **Document findings**: Create architecture map of PostgreSQL touchpoints
3. **Build MVP**: Follow Step-by-Step Implementation Plan
4. **Verify**: Run manual test checklist against `data/wibwobworld.sqlite`
5. **Iterate**: Only add v2 features after MVP verified working
