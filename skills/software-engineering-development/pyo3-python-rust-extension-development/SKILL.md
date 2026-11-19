---
name: pyo3-python-rust-extension-development
description: Build or debug PyO3 native Python modules and Rust-to-Python boundaries, including ownership, exceptions, interpreter attachment, and wheel import behavior.
---

# PyO3 Python Rust Extension Development

1. Inspect Cargo.lock, Cargo.toml, pyproject.toml, supported Python interpreters and the installed PyO3 version. Use the matching user guide: object wrappers, interpreter attachment and free-threading APIs vary across versions.
2. Reproduce from the Python entry point, not only `cargo build`. Check the native library name, `#[pymodule]` export and Python package/import layout together, including mixed Python/Rust packages and the selected interpreter environment.
3. Keep Python object access within the required interpreter attachment and object lifetime. Do not retain borrowed Python references beyond their scope or access Python objects inside detached Rust work. Check callback, lock and thread interactions before releasing interpreter access around expensive work.
4. Convert Rust failures into intentional Python exceptions through the module's result contract. Verify conversions for invalid values, missing values, overflow and Python-raised exceptions; avoid panics as normal error handling at the language boundary.
5. Reuse the existing build backend. If it uses maturin, distinguish development installation from built-wheel validation: install the wheel into an isolated environment and import/call the public API there. Check supported interpreter, platform and ABI combinations before making portability claims.
6. Run relevant Rust tests and Python API tests, including repeated calls, error propagation and any changed concurrency path. A Rust compile does not prove module initialization, Python-level behavior or wheel compatibility.

Keep packaging and API changes within the requested scope. Do not assume free-threaded Python or limited-API compatibility without checking the project's PyO3 features and supported interpreter matrix.
