The key dependency of ISPC binary on Linux, which defines compatibility with different Linux distributions, is GLIBC version.

Here's the GLIBC versions used in different distributions:
| Distro                            | GLIBC version |
|-----------------------------------|---------------|
| Ubuntu 16.04                      | 2.23          |
| Ubuntu 18.04                      | 2.27          |
| Ubuntu 20.04                      | 2.31          |
| Ubuntu 21.04                      | 2.33          |
| CentOS 7 / RHEL 7.x               | 2.17          |
| CentOS 8 / RockyLinux8 / RHEL 8.x | 2.28          |
| SLES 12 SP5                       | 2.22          |
| SLES 15 SP3                       | 2.31          |

The releases are built on `CentOS 7`, which has the oldest GLIBC among currently supported distributions.

UPDATE July 2024:
CentOS 7 was supported until June 2024 and has been removed. 

Ubuntu 18.04 LTS:

Standard Support: April 2018 to April 2023 (5 years)
Extended Security Maintenance (ESM): April 2023 to April 2028 (additional 5 years of support with a subscription)

Ubuntu 20.04 LTS:

Standard Support: April 2020 to April 2025 (5 years)
Extended Security Maintenance (ESM): April 2025 to April 2030 (additional 5 years of support with a subscription)

Rocky Linux 8:

Full Support: Until May 31, 2024
Maintenance Support: From June 1, 2024, to May 31, 2029
