## Kassahun Sanayew

I'm a **Software Engineer at CVS Health** with a master's degree in Computer Engineering from the University of Florida. I build storage engines and developer tools, and I contribute to C++ libraries and database engines.

### Selected open-source contributions

- **NVIDIA stdexec** · Traced corrupted lambda captures to an MSVC compiler bug and disabled the affected optimization on MSVC. [#2383](https://github.com/NVIDIA/stdexec/pull/2383)
- **NVIDIA CCCL** · Added `__float128` support to [CUDA math functions](https://github.com/NVIDIA/cccl/pulls?q=is%3Apr+author%3AKassaSana+is%3Amerged). For [lround and llround](https://github.com/NVIDIA/cccl/pull/12398), I checked 3.7 million in-range inputs against libquadmath and deliberately introduced rounding errors to verify the tests caught them.
- **DuckDB** · Fixed a query bug where one aggregate's `ORDER BY` could change which rows another aggregate counted as distinct. [#27852](https://github.com/duckdb/duckdb/pull/27852)
- **Apache DataFusion** · Made the SQL CLI [respect the configured recursion limit](https://github.com/apache/datafusion/pull/25807) and [reject invalid time zones when set](https://github.com/apache/datafusion/pull/25788).

[Browse my merged contributions](https://github.com/pulls?q=is%3Apr+author%3AKassaSana+is%3Amerged+-user%3AKassaSana+is%3Apublic)

### Projects

- **[DurableKV](https://github.com/KassaSana/durablekv)** · A C++20 key-value store built on an LSM tree. It uses a write-ahead log for crash recovery and Bloom filters to skip unnecessary disk reads.
- **[Snapback](https://github.com/KassaSana/Snapback)** · A desktop focus tracker that helps you pick up where you left off. Activity data stays on your machine. [Try the live demo](https://kassasana.github.io/Snapback/)

[Portfolio](https://kassasana.github.io) · [LinkedIn](https://www.linkedin.com/in/kassahun-sanayew-a39164223/) · [Email](mailto:k.sanayew@ufl.edu)
