# MyFS — Chapter 1: Introduction

## 1.1 Initiation

### Initial System Description

This project focuses on the design and implementation of a standalone filesystem and formatting utility (`mkfs`) in C++, based on a defined subset of the Linux **Ext2** standard augmented with **tree-based directory indexing (HTree / B-Tree)**. The system operates in userspace on top of a virtual disk file (`disk.img`) via a command-line interface (CLI) and, at a later stage, via a FUSE adapter.

* **Rationale:** Gaining a deep understanding of the operating system storage layer while tackling a concrete algorithmic challenge — separating filenames from Inodes, multi-level block mapping, and directory lookups in $O(\log K)$ instead of simple linear scanning as in FAT.

* **Expected Challenges:**
  1. Precise byte- and bit-level manipulation (Little-Endian, offsets, and allocation bitmaps).
  2. Implementing a search tree on disk blocks (filename hashing, binary search, and block splitting).
  3. Implementing mapping and recursive deallocation of the indirect pointer hierarchy (single, double, and triple indirect) without block leaks.
  4. Preventing silent data corruption on disk while maintaining a realistic scope within the project timeframe.

### Target Users

* **Operating Systems Students:** A clean educational tool with event logging (`Logger`) for understanding how a filesystem works under the hood.
* **Linux Developers and Users:** A safe userspace tool for creating, inspecting, and editing disk images (`disk.img`) without root privileges or risking kernel stability.

### Goals and Objectives

1. Enable initialization and formatting of a raw file into an active storage partition.
2. Provide fast, hierarchical management of files and directories of any supported size within the partition (creation, lookup, reading, writing, and deletion).
3. Ensure persistent, consistent data storage across runs.
4. Enable integrity verification of the disk image using standard Linux checking tools.
5. Provide a safe userspace working environment with clear error reporting and operation logging.

### Problems, Benefits, and Savings

* **Problems:** Kernel-space development (Ring 0) is exposed to system crashes (Kernel Panics); simple filesystems (such as FAT) scan directories linearly ($O(N)$); and industrial implementations are too complex for learning or targeted experimentation.
* **Benefits and Services:** Full process-level fault isolation with no risk to the physical disk, efficient directory lookup, fast troubleshooting via `Logger`, and services for formatting, navigation, reading/writing, deletion, and inspecting file and partition status.

### Review of Existing Solutions

| Existing Solution | Advantages | Disadvantages | Difference from This Project |
| --- | --- | --- | --- |
| **Linux Kernel Ext2 (`fs/ext2`)** | Full industrial implementation, stable, fast, and integrated into VFS. | Runs in Ring 0, complex codebase; classic version (without `dir_index`) scans directories linearly. | Implements a clean userspace subset that includes tree-based directory indexing. |
| **FAT16 / FAT32** | Simple and supported by every operating system. | No Inodes; linear scan ($O(N)$) inside every directory. | Based on Inodes, Bitmaps, and $O(\log K)$ lookup in an index tree. |
| **Flat Dictionary (JSON / Key-Value)** | Very simple to implement. | No true directory hierarchy; renaming directories is expensive; requires loading into RAM. | Implements a true directory tree on a block-based disk. |
| **Ext4 (Linux)** | High durability (Journaling) and excellent performance (Extents, HTrees). | Massive engineering complexity unrealistic for an independent implementation. | Adopts tree-based directory indexing, but focuses on the Ext2 core without Journaling or Extents. |

### Technologies and Caveats

* **Technologies:** C++20 (direct control over binary memory structures), Linux x86_64 (Little-Endian and verification tools such as `e2fsck`), CLI interface, and optional integration with FUSE (`libfuse`).

* **Caveats and Precision of Claims:**
  * **Compatibility:** Format-level compatibility only for the implemented core components, not a full replacement for the Linux kernel driver.
  * **Performance:** Efficient $O(\log K)$ directory lookup, but without a Page Cache, Read-Ahead, or production optimizations — the emphasis is on structural correctness.
  * **Safety and Concurrency:** Intended for single-user, single-threaded use; there are no locks (`flock`) and no protection against concurrent access by multiple processes.
  * **Reliability:** No Journaling (Ext3) or write barriers — a sudden crash mid-write may leave the disk in an inconsistent state.

### Project Scope

| Area | **In-Scope** | **Out-of-Scope** |
| --- | --- | --- |
| **Disk Layout** | Superblock, BGDT, Block/Inode Bitmaps, Inode Table; fixed 4KB block size, support for multiple block groups with simple sequential allocation. | Dynamic block sizes, Backup Superblocks, partition resizing, Orlov Allocator. |
| **Directory Indexing** | **Index tree (HTree / B-Tree)** of depth 1–2 levels: 32-bit hashing, binary search, leaf block splitting (Block Split), and hash collision handling. | Support for all historical Linux hashing algorithms, arbitrary-depth trees, block merging on deletion. |
| **Data Mapping** | Full Ext2 pointer hierarchy: 12 direct pointers + single, double, and triple indirect pointers (no artificial file-size limit, up to partition and Ext2 limits). | Sparse files, Extents mechanism (Ext4). |
| **Files and Permissions** | Regular files and directories only; storing valid default fields (`mode`, `uid`, `gid`, timestamps). | Hard/Soft Links, device files, ACLs, `xattr`, and permission enforcement (RWX / users — optional future extension only after completing the rest of the project). |
| **Reliability and Hardware** | Orderly flush and offline verification (`e2fsck`), operating on `disk.img`. | Journaling (Ext3 — optional future extension), crash recovery, encryption/compression, direct hardware access. |

---

## 1.2 System Specification

### Layered Architecture

1. **`BlockDevice`:** Reading and writing 4KB blocks against `disk.img` (`read_block`, `write_block`).
2. **`Superblock & BitmapManager`:** Managing global metadata and allocating/freeing blocks and Inodes across block groups.
3. **`InodeManager`:** Managing Inode records and translating file offsets to physical blocks via the full pointer hierarchy (direct and single, double, and triple indirect).
4. **`DirectoryIndex & PathResolver`:** Path parsing, binary search in the directory index, and block splitting.
5. **`CLI Shell` / `FUSE` + `Logger`:** User interface, operation logging, and debugging support.

### Capabilities by User Role

* **System Administrator:** Formatting a disk (`mkfs`), opening/closing/mounting, displaying partition and index status, controlling `Logger` verbosity.
* **End User:** Navigating and listing directories (`ls`, `cd`), creating files and directories (`touch`, `mkdir`), reading and writing (`read`, `write`, `cat`), deleting (`rm`, `rmdir`), and displaying metadata (`stat`).

### Planned Black-Box Tests

| # | Test Name | What Is Tested | Execution & Expected Result |
| --- | --- | --- | --- |
| **1** | **Standard Formatting (`mkfs`)** | Validity of the initial Ext2 structure. | Run `mkfs` and check with `e2fsck -fn disk.img` $\rightarrow$ exit code 0 with no errors. |
| **2** | **Data Persistence** | Preserving files and directories across runs. | Create and write, close process, reopen and read $\rightarrow$ content matches original. |
| **3** | **Crossing Indirect Pointer Levels** | Transition from direct (48KB) to single indirect ($\sim 4\text{MB}$) and double indirect. | Write a 6MB file, read back and compare `sha256sum` + `e2fsck` verification $\rightarrow$ full match with no errors. |
| **4** | **Block Split (HTree Split)** | Index tree correctness beyond single-block capacity. | Create 500 files in one directory and perform random lookups $\rightarrow$ located correctly in 2 block reads (index + leaf). |
| **5** | **Disk Full (`ENOSPC`)** | Handling out-of-space conditions while maintaining consistency. | Write exceeding a 1MB disk size $\rightarrow$ returns `ENOSPC` without crashing, without orphan blocks, and without corrupting existing files. |
| **6** | **Deletion and Space Reclamation** | Recursive deallocation of data blocks, indirect pointer blocks, and Inodes. | Write large files (including double indirect) up to 80% of disk capacity, delete them, and rewrite the same volume $\rightarrow$ full success with no block leaks. |
| **7** | **Corrupted / Unformatted Disk** | Detecting an invalid file. | Open a random file without the `0xEF53` magic number $\rightarrow$ rejected with a clear error message. |
| **8** | **Edge-Case Errors & Hash Collisions** | Invalid requests and identical hashes for two names. | Test `EEXIST`, `ENOENT`, `ENOTEMPTY`, `ENAMETOOLONG` and lookup of two files with identical hashes $\rightarrow$ accurate error codes and correct differentiation by filename string. |

### Schedule Planning and Management

*(The "Actual" column shows only stages completed so far.)*

| Stage | Scope of Work | Planned Schedule | Actual Schedule |
| --- | --- | --- | --- |
| **A** | Research (Ext2, HTree, Endianness), specification, and project scoping | September – November | Done (September – December) |
| **B** | `BlockDevice`, `Logger`, and `mkfs` formatting utility | December – January | Not yet started (in early development) |
| **C** | `BitmapManager`, `InodeManager`, file read/write (including indirect pointers) | January – February | Not yet started |
| **D** | Directory indexing (HTree / B-Tree), block splitting, and recursive deletion | February – March | Not yet started |
| **E** | CLI interface and FUSE adapter | April | Not yet started |
| **F** | System test execution and completing the project book | May | Not yet started |

### Risk Management

*(The "Actions Taken" column shows only steps carried out so far.)*

| Risk | Level | Planned Mitigation | Actions Taken |
| --- | --- | --- | --- |
| **Index tree complexity and scope creep** | High | Limit the tree to 1–2 levels and exclude secondary features or mark them as optional future extensions (Journaling, permission enforcement, links, Sparse Files). | Strict scope defined in the specification document. |
| **Silent data corruption and block leaks** | High | Early `Logger` implementation, clean rollback on `ENOSPC`, and running `e2fsck` after writing and deleting multi-level files. | Edge-case test plan defined; `Logger` implementation planned for Stage B. |
| **Difficulty debugging in FUSE** | Medium | Isolate the engine into a standalone library tested first via CLI with GDB and Sanitizers. | Layered, decoupled architecture designed. |

---

## 1.3 Domain Description — Capability Analysis

**Client Side:** CLI interface or user process (via FUSE) issuing commands. **Server Side:** Filesystem engine managing `disk.img`.

### 1. Formatting the Filesystem (`mkfs`)

* **Purpose:** Turns a raw file into an empty Ext2 partition with an indexed root directory (`/`).
* **Required Operations:** Accept path and size and zero-initialize the file; compute block groups, block counts, and Inode counts; write `Superblock` (with `0xEF53`) and `BGDT`; initialize Bitmaps and mark reserved resources; create `Inode 2` with an index block and `.` and `..` entries; sync the disk.
* **Objects:** `BlockDevice`, `Superblock`, `GroupDescriptor`, `BitmapManager`, `Inode`, `Logger`.

### 2. Indexed Path Resolution

* **Purpose:** Translates a hierarchical path to an Inode number using $O(\log K)$ lookup in each directory.
* **Required Operations:** Split path into components starting from `Inode 2`; for each component: compute `uint32_t hash` of the name, binary search the index block (`[hash, block_ptr]`), read the single leaf block, verify the filename string (to guard against hash collisions), and retrieve the Inode (or return `ENOENT`).
* **Objects:** `PathResolver`, `DirectoryIndex`, `HashFunction`, `DirEntry`, `InodeManager`, `BlockDevice`, `Logger`.

### 3. File/Directory Creation & Block Split (`Create / Mkdir & Block Split`)

* **Purpose:** Allocates a new Inode and inserts it into the parent directory's index tree.
* **Required Operations:** Locate the parent directory and validate name and non-duplication (`EEXIST`); allocate an Inode from `Inode Bitmap` and initialize it; compute the name hash and locate the leaf block; insert the entry. If the block is full — **Block Split**: allocate a new block, move half of the hash range into it, and insert the median key into the index block.
* **Objects:** `BitmapManager`, `InodeManager`, `DirectoryIndex`, `HashFunction`, `Superblock`, `BlockDevice`, `Logger`.

### 4. File Read and Write (`Read / Write`)

* **Purpose:** Reads or writes a byte stream at a given offset through the full Ext2 pointer hierarchy.
* **Required Operations:** Compute logical block ($\lfloor \text{offset} / 4096 \rfloor$) and translate it to a physical block via 12 direct pointers (`i_block[0..11]`) or the indirect pointer tree (single `i_block[12]`, double `i_block[13]`, triple `i_block[14]`); on write: allocate pointer and data blocks from `Block Bitmap` (with clean `ENOSPC` handling), perform Read-Modify-Write on partial block writes, and update `i_size`; return the number of bytes processed.
* **Objects:** `InodeManager`, `BitmapManager`, `BlockDevice`, `Superblock`, `Logger`.

### 5. File Deletion and Resource Reclamation (`Unlink`)

* **Purpose:** Removes a file from its parent directory and recursively frees all of its blocks and Inode.
* **Required Operations:** Locate the leaf block in the parent directory and remove the entry; free all direct blocks and recursively traverse the indirect pointer trees (single, double, and triple) to free both data blocks and pointer blocks in `Block Bitmap`; free the Inode in `Inode Bitmap` and update free-space counters.
* **Objects:** `DirectoryIndex`, `InodeManager`, `BitmapManager`, `Superblock`, `BlockDevice`, `Logger`.
