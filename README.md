# parallel-matrix-multiplication

C systems programming project using POSIX threads for parallel matrix 

multiplication



\## Project Overview

This program multiplies two matrices using multithreading. Each cell in the resulting matrix is calculated by a separate POSIX thread.



\## Coursework

This project was completed for my ACO350 Systems Programming course using instructor-provided starter code.



\## My Contributions

\-Implemented the multithreaded portion of the starter program by creating one POSIX thread for each result cell and assigning each thread the row and column information needed to calculate its cell.

\-Passed row and column information to each thread so it could calculate its assigned result cell.

\- Used `pthread\_join()` to wait for all worker threads to finish before displaying the completed matrix.



\## Provided Materials

The course provided starter code, including the basic program structure and functions for reading and printing matrices. My work focused on completing the sections marked `TO DO`.



\## Concepts Used

\- C

\- POSIX threads (Pthreads)

\- Multithreading

\- Matrix multiplication

\- Thread creation and synchronization

