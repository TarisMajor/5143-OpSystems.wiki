### [File Structure](file-structure)
The file structure in an operating system defines how data is logically stored and organized. It's crucial for efficient data retrieval and storage management.

### [File Attributes](file-attributes)
[Attributes](file-attributes) are metadata associated with files, including:
- **Name**: The file's identifier.
- **Type**: Indicates the file's content type (e.g., text, binary).
- **Location**: Where the file is stored on the disk.
- **Size**: The file's size in bytes.
- **Protection**: Permissions indicating who can read, write, or execute the file.
- **Timestamps**: Information on creation, modification, and access times.

![100_000-files_5-bytes_each_--_400_megs_of_slack_space](https://github.com/user-attachments/assets/de07d5d8-929a-4a69-88bc-b67d8207888a)

### [File Operations](file-operations)
Common operations include:
- **Create**: Creating a new file.
- **Read**: Reading data from a file.
- **Write**: Writing data to a file.
- **Delete**: Removing a file.
- **Open/Close**: Opening a file for access and closing it after operations are complete.

### [File System Implementation](file-system-implementation)
This involves the methods and data structures used by the operating system to store, manage, and retrieve files on storage media.

### [Directory Structures](directory-structures)

- #### [Single-Level Directory](single-level-directory)
All files are contained in a single directory, simple but inefficient for larger systems.

- #### [Two-Level Directory](two-level-directory)
Each user has a separate directory under a master directory, improving organization.

- #### [Tree-Structured Directory](tree-structured-directory)
A hierarchical directory structure where directories can contain subdirectories and files, offering flexibility and scalability.

### [File Allocation Methods](file-allocation-methods)

- #### [Contiguous Allocation](contiguous-allocation)
Files occupy consecutive blocks on the disk. This simplifies access but can cause fragmentation.

- #### [Linked Allocation](linked-allocation)
Files are composed of linked blocks scattered throughout the disk, reducing fragmentation but potentially slowing access.

- #### [Indexed Allocation](indexed-allocation)
An index block points to the file’s scattered blocks, combining efficient access and reduced fragmentation.

### [Disk Scheduling Algorithms](disk-scheduling-algorithms)

- #### [First-Come, First-Served (FCFS)](first-come-first-served)
Processes disk requests in the order they arrive, simple but can lead to inefficiency.

- #### [Shortest Seek Time First (SSTF)](shortest-seek-time-first)
Selects the request closest to the current head position, optimizing seek time but can cause starvation.

- #### [SCAN/Elevator](scan/elevator)
The disk arm moves in one direction, fulfilling requests until it reaches the end, then reverses direction.

- #### [Circular SCAN (C-SCAN)](circular-scan)
Like SCAN, but only services requests in one direction, then quickly returns to the start.

- #### [LOOK and C-LOOK](look-and-c-look)
Similar to SCAN and C-SCAN but only goes as far as the last request in each direction.

### [Journaling](journaling)
A technique ensuring data integrity by keeping a log (journal) of changes, enabling recovery in case of a crash.

### [RAID Levels](raid-levels)
RAID (Redundant Array of Independent Disks) is used for data redundancy and performance improvement. Common levels include:
- **RAID 0**: Striping, no redundancy.
- **RAID 1**: Mirroring, data duplication.
- **RAID 5**: Striping with parity, balance between performance and redundancy.
- **RAID 6**: Similar to RAID 5 but with extra parity for more fault tolerance.

### [Access Control Lists (ACL)](access-control-lists)
ACLs specify which users or system processes are granted access to objects and what operations are allowed on given objects.

### Sources for Further Reading
- [Operating System Concepts by Abraham Silberschatz, Peter B. Galvin, and Greg Gagne](https://www.amazon.com/Operating-System-Concepts-Abraham-Silberschatz/dp/1118063333)
- [Modern Operating Systems by Andrew S. Tanenbaum](https://www.amazon.com/Modern-Operating-Systems-Andrew-Tanenbaum/dp/013359162X)
- [Linux Kernel Documentation](https://www.kernel.org/doc/html/latest/)
- [Wikipedia - File Systems](https://en.wikipedia.org/wiki/File_system)
