# Operating System Simulator Project Report

## Title:

Digital Lab Operating System Simulator

## Motivation:

Operating system concepts such as memory management, file systems, disk scheduling, access control, and system logging are often difficult to understand only through theory. These topics involve internal decisions that normally happen invisibly inside a real operating system. The motivation behind this project is to provide an interactive simulator that makes these internal operations visible, measurable, and easier to analyze.

This project helps students observe how an operating system manages pages, frames, files, disk requests, user permissions, and logs. Instead of only studying algorithms from notes, the user can enter sample data, run simulations, compare results, and understand the trade-offs involved in each operating system component.

## Concept (Problem Statement):

The problem addressed by this project is the lack of a simple, visual, and educational environment for demonstrating multiple core operating system services in one place. Many operating system topics are taught separately, but in a real system these services work together. For example, file operations require access control, memory management affects performance, disk scheduling affects I/O efficiency, and logging supports monitoring and auditing.

The project implements a browser-based operating system simulator that demonstrates:

1. Paging-based memory management with FIFO page replacement.
2. Virtual memory and swap-space tracking.
3. Hierarchical file system management with indexed file allocation.
4. Disk scheduling algorithms and seek-time comparison.
5. Role-Based Access Control (RBAC) for security.
6. Subsystem-wise system logging and statistics.

The simulator allows users to perform operations such as page requests, FIFO simulations, file creation, file writing, file reading, file deletion, disk scheduling comparison, user login, permission checking, violation logging, and performance monitoring.

## Deliverables

The main deliverables of the project are:

1. A web-based operating system simulator developed using React, TypeScript, Vite, and Tailwind CSS.
2. Memory management module implementing paging and FIFO page replacement.
3. Virtual memory module for swap-out and swap-table simulation.
4. File system module implementing directories, files, permissions, and indexed block allocation.
5. Disk scheduling module implementing FCFS, SSTF, SCAN, C-SCAN, LOOK, and C-LOOK algorithms.
6. Security module implementing user authentication and Role-Based Access Control.
7. Logging module maintaining separate logs for memory, file system, disk, security, and system events.
8. Statistics dashboard showing memory, file system, security, and virtual memory metrics.
9. Demo data and sample scenarios for testing different operating system concepts.

## Background/Theory:

An operating system acts as an interface between users, applications, and hardware. It manages resources such as memory, files, storage devices, users, and I/O requests. This simulator focuses on important operating system services that are commonly studied in an Operating Systems course.

Memory management is responsible for allocating main memory to processes. In paging, a process is divided into fixed-size pages, and physical memory is divided into fixed-size frames. A page table maps process pages to physical frames. If a required page is not present in memory, a page fault occurs. Page replacement algorithms decide which page should be removed when memory is full. This project uses FIFO, where the page that entered memory first is removed first.

Virtual memory allows a system to use secondary storage as an extension of main memory. When a page is removed from physical memory, it can be placed into swap space. The simulator represents this using a swap table that stores process ID, page number, and disk block number.

The file system organizes data in files and directories. A hierarchical file system stores directories in a tree-like structure. Files have metadata such as name, owner, permissions, creation time, modification time, content, and block list. Indexed allocation stores a list of blocks used by each file, making it easier to track file storage.

Disk scheduling is used to decide the order in which disk I/O requests are served. Since disk head movement is expensive, good scheduling can reduce total seek time. The simulator compares FCFS, SSTF, SCAN, C-SCAN, LOOK, and C-LOOK algorithms using total seek time and average seek time.

Security management controls who can access which resources. This project uses Role-Based Access Control. Users are assigned roles such as admin, student, and guest. Each role has a fixed set of permissions. Admin users can create, read, write, modify, and delete. Student users can create, read, write, and modify. Guest users can only read.

Logging is important for monitoring and auditing. The simulator records operations from memory, file system, disk, security, and system modules. Logs help trace successful operations, warnings, access denials, and security violations.

## Procedure / Methodology:

The project was developed as a modular simulator. Each operating system service was implemented as a separate subsystem, and all subsystems were connected through a global operating system context.

First, the memory management module was created. It defines a simulated memory size of 512 MB, a page size of 4 KB, and 131,072 total frames. It maintains a frame table, free-frame list, page tables for processes, and a FIFO queue. When a page is requested, the simulator checks whether it is already loaded. If it is present, the request is counted as a page hit. If it is not present, the request is counted as a page fault and the page is loaded into a free frame. If no free frame is available, FIFO replacement is applied.

Second, the virtual memory module was implemented. It stores swapped-out pages in a swap table using a process ID and page number as the key. Each swapped page receives a simulated disk block number. The module tracks swap-in count, swap-out count, pages on disk, and blocks used.

Third, the file system module was developed. It uses a root directory with child directories and files. The simulator supports directory navigation, directory creation, file creation, file writing, file reading, file deletion, file information, listing, and tree display. Each file stores its content, owner, permission string, timestamps, and indexed block list. A block size of 512 bytes is used for calculating file blocks.

Fourth, the disk scheduling module was implemented. It accepts a queue of disk cylinder requests and an initial head position. The simulator then calculates service order, head movement sequence, total seek time, and average seek time for each selected algorithm. A comparison mode runs all supported algorithms and identifies the best result based on minimum total seek time.

Fifth, the security module was created. It includes default users: admin, alice, bob, and visitor. Passwords are stored using a simple hash function for simulation purposes. The module supports login, logout, user creation, permission checking, access logging, and violation logging. File system operations are checked against the current user's role permissions.

Sixth, a logging module was implemented. It records logs separately for memory, file system, disk, security, and system events. These logs can be viewed and filtered in the simulator.

Finally, a statistics dashboard was created to combine the results from all modules. It displays memory utilization, hit ratio, file count, security violations, users online, virtual memory activity, file system statistics, and security statistics.

## Data Collection (If required):

The project does not require external real-world data. All data is generated through user input, predefined demo values, and simulator operations.

The default memory demo uses the following page reference string:

1 2 3 4 5 1 6 7 2 8

The default number of frames for the FIFO demo is:

4

The default disk scheduling demo uses the following request queue:

98 183 37 122 14 124 65 67

The default initial disk head position is:

53

The file system is seeded with sample directories and files, including a Student directory, an Admin directory, a readme file, a configuration file, and a report file.

The default users are:

admin / admin123 / admin
alice / alice123 / student
bob / bob123 / student
visitor / guest123 / guest

During simulation, the collected data includes page hits, page faults, fault ratio, hit ratio, used frames, free frames, swap count, disk seek time, average seek time, file count, directory count, access log entries, and security violations.

## Flowchart / Block diagram:

Text-based block diagram:

User Interface
|
v
Operating System Context
|
+--------------------+--------------------+--------------------+--------------------+--------------------+
|                    |                    |                    |                    |
v                    v                    v                    v                    v
Memory Manager       File System          Disk Scheduler       Security Manager     Logger Manager
|                    |                    |                    |                    |
v                    v                    v                    v                    v
Page Tables          Directories          Seek-Time Results    Users and Roles      Subsystem Logs
Frame Table          Files                Service Order        Permissions          System Logs
FIFO Queue           Indexed Blocks       Algorithm Compare    Access Logs          Filtered Logs
|
v
Virtual Memory Manager
|
v
Swap Table

Process flow:

1. User selects a simulator module.
2. User enters input values or loads demo values.
3. The selected module processes the request.
4. Security checks are applied where required.
5. The operation result is generated.
6. Logs and statistics are updated.
7. The dashboard displays updated output and analysis.

## Analysis:

The memory management module demonstrates how paging divides memory into equal-sized frames. With 512 MB of memory and a 4 KB page size, the simulator calculates 131,072 frames. The FIFO algorithm is simple because it only needs to remove the oldest loaded page. Its main advantage is low overhead, but its disadvantage is that it may remove a page that is still needed soon. The simulator also explains Belady's anomaly, where increasing the number of frames does not always reduce page faults in FIFO.

The virtual memory module shows how pages can be moved from memory to disk. Each swap-out operation stores the page in a simulated disk block. This helps demonstrate how an operating system handles memory pressure. However, excessive swapping can reduce performance and cause thrashing.

The file system module demonstrates hierarchical storage and indexed allocation. Directories can contain files and subdirectories. Files maintain block lists according to content size. This makes it possible to observe how file metadata and storage allocation change after write and append operations.

The disk scheduling module shows that request order has a major effect on disk performance. FCFS is fair and simple but may produce large head movement. SSTF usually reduces seek time by selecting the closest request next, but it can delay requests that are far away. SCAN and LOOK provide more balanced movement patterns by serving requests in directional order.

The security module demonstrates that file operations should not be allowed only because a user requests them. Permissions must be checked before sensitive operations. The visitor user has only read permission, so a delete request by visitor is denied and recorded as a security violation.

The logging module supports accountability. Every important operation can be recorded in the related subsystem log. This makes it easier to debug simulator behavior and review security-related events.

## Results:

The simulator successfully implements the required operating system modules and allows the user to interact with them from a single dashboard.

For the default FIFO memory simulation:

Page reference string: 1 2 3 4 5 1 6 7 2 8
Frames: 4
Total requests: 10
Page hits: 0
Page faults: 10
Hit ratio: 0%
Fault ratio: 100%

This result occurs because pages 1 and 2 are requested again only after they have already been removed by FIFO replacement.

For the default disk scheduling simulation:

Request queue: 98, 183, 37, 122, 14, 124, 65, 67
Initial head position: 53

FCFS total seek time: 640
SSTF total seek time: 236
SCAN total seek time: 299
C-SCAN total seek time: 322
LOOK total seek time: 299
C-LOOK total seek time: 322

For this demo input, SSTF gives the lowest total seek time in the implemented comparison.

For the file system module, the simulator creates a hierarchical directory structure and supports file creation, writing, reading, deletion, and block-list updates. The sample file system includes Student and Admin directories with demonstration files.

For the security module, the simulator successfully logs in users, displays their roles, checks permissions, and records violations. In the security demo, the visitor user attempts to delete config.cfg from the Admin directory. Since visitor is a guest and guest users only have read permission, the delete operation is denied and a security violation is logged.

For the logging and statistics modules, the simulator records subsystem events and displays updated values for memory usage, page faults, file count, user count, access log size, and security violations.

## Discussion on Results:

The results show that the simulator is useful for understanding operating system behavior through practical examples. The FIFO result demonstrates that simple algorithms are not always efficient. Although FIFO is easy to implement, it can produce a high page fault rate depending on the reference string.

The disk scheduling results show the importance of algorithm selection. FCFS gives the highest seek time for the default data because it follows the request order without optimization. SSTF performs best for the default queue because it always chooses the closest request. However, SSTF may cause starvation in some cases, so it is not always the best choice for fairness.

The file system results show how files and directories can be represented using structured data. Indexed allocation makes file block tracking clear because each file stores its own block list. This is useful for educational purposes because students can directly observe file metadata.

The security results show that access control is necessary for protecting resources. The RBAC model clearly separates users according to their roles. Admin users have the highest privileges, students have limited write-related permissions, and guests are restricted to reading only. The violation log proves that unauthorized operations are detected and recorded.

The logging results show that subsystem-wise logs improve traceability. Separate logs make it easier to identify which part of the simulated operating system produced an event. The trade-off is that maintaining multiple logs can increase management overhead compared to a single combined log.

Overall, the simulator achieves its purpose by connecting theoretical operating system concepts with interactive demonstration and measurable output.

## Concluding Remarks:

The Digital Lab Operating System Simulator provides an integrated educational environment for learning important operating system concepts. It combines memory management, virtual memory, file system operations, disk scheduling, security, logging, and statistics in a single project.

The project demonstrates how different operating system components work individually and how they relate to one another. It also highlights important trade-offs such as simplicity versus efficiency in FIFO, fairness versus optimization in disk scheduling, flexibility versus security in RBAC, and detailed auditing versus logging overhead.

This simulator can be further improved by adding more page replacement algorithms such as LRU and Optimal, implementing real swap-in behavior in the user interface, adding file permission checks at the individual file level, supporting more disk scheduling variations, and exporting reports from the dashboard.

In conclusion, the project successfully fulfills its objective of making operating system concepts easier to understand through simulation, interaction, and analysis.

## Reference

1. Silberschatz, A., Galvin, P. B., and Gagne, G. Operating System Concepts.
2. Tanenbaum, A. S., and Bos, H. Modern Operating Systems.
3. Stallings, W. Operating Systems: Internals and Design Principles.
4. React Documentation: https://react.dev/
5. TypeScript Documentation: https://www.typescriptlang.org/docs/
6. Vite Documentation: https://vite.dev/
7. Tailwind CSS Documentation: https://tailwindcss.com/docs
