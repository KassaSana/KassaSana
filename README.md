## Kassahun Sanayew

I'm a **Software Engineer at CVS Health** with a master's degree in Computer Engineering from the University of Florida. I build storage engines and developer tools, and I contribute to C++ libraries and database engines.

### Open source

- **NVIDIA CCCL** · Added IEEE 754 binary128 (`__float128`) support to **17 math functions**, closing **17 issues** across [9 merged PRs](https://github.com/NVIDIA/cccl/pulls?q=is%3Apr+is%3Amerged+author%3AKassaSana+Enable+__float128+in%3Atitle). I also [worked around a rounding bug in Clang versions before 19](https://github.com/NVIDIA/cccl/pull/13153). I compared [lround and llround](https://github.com/NVIDIA/cccl/pull/12398) against libquadmath on about 3.7 million in-range inputs with **zero mismatches**.
- **NVIDIA stdexec** · Traced corrupted lambda captures to an MSVC compiler bug and disabled the affected optimization on MSVC. [#2383](https://github.com/NVIDIA/stdexec/pull/2383)
- **DuckDB** · Fixed a query bug where one aggregate's `ORDER BY` could change which rows another aggregate counted as distinct. [#27852](https://github.com/duckdb/duckdb/pull/27852)
- **Apache DataFusion** · Made the SQL CLI [respect the configured recursion limit](https://github.com/apache/datafusion/pull/25807) and [reject invalid time zones when set](https://github.com/apache/datafusion/pull/25788).

[Browse all 21 merged pull requests across 8 external repositories](https://github.com/pulls?q=is%3Apr+author%3AKassaSana+is%3Amerged+-user%3AKassaSana+is%3Apublic)

### Projects

- **[DurableKV](https://github.com/KassaSana/durablekv)** · A C++20 key-value store built on an LSM tree. It uses a write-ahead log for crash recovery and Bloom filters to skip unnecessary disk reads.
- **[Snapback](https://github.com/KassaSana/Snapback)** · A desktop focus tracker that helps you pick up where you left off. Activity data stays on your machine. [Try the live demo](https://kassasana.github.io/Snapback/)

[Portfolio](https://kassasana.github.io) · [LinkedIn](https://www.linkedin.com/in/kassahun-sanayew-a39164223/) · [Email](mailto:k.sanayew@ufl.edu)
