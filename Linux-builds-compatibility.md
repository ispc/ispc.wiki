The key dependency of ISPC binary on Linux, which defines compatibility with different Linux distributions, is GLIBC version.

Here's the GLIBC versions used in different distributions:

| Distro                            | GLIBC version | Support ends      | Extended support ends  |
|-----------------------------------|---------------|-------------------|------------------------|
| Ubuntu 16.04                      | 2.23          | April 2021        | April 2024             |
| Ubuntu 18.04                      | 2.27          | April 2023        | April 2028             |
| Ubuntu 20.04                      | 2.31          | April 2025        | April 2030             |
| Ubuntu 22.04                      | 2.35          | April 2027        | April 2032             |
| CentOS 7 / RHEL 7.x               | 2.17          | June 30, 2024     | June 30, 2026 (for RH) |
| CentOS 8 / RockyLinux8 / RHEL 8.x | 2.28          | May 2024          | May 2029               |
| SLES 12 SP5                       | 2.22          | October 31, 2022  | October 31, 2024       |
| SLES 15 SP3                       | 2.31          | December 2023     | No extended support    |
| Fedora 39                         | 2.38          | October 2024      | No extended support    |


The releases are built on `CentOS 7`, which has the oldest GLIBC among currently supported distributions.

UPDATE July 2024:
CentOS 7 was supported until June 2024 and has been removed. 
