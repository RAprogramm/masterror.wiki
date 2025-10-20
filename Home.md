# masterror Wiki

<div align="center">

**Framework-agnostic application error types for Rust**

[![Crates.io](https://img.shields.io/crates/v/masterror)](https://crates.io/crates/masterror)
[![docs.rs](https://img.shields.io/docsrs/masterror)](https://docs.rs/masterror)
[![MSRV](https://img.shields.io/badge/MSRV-1.90-blue)](https://github.com/RAprogramm/masterror)

</div>

---

## Table of Contents

### Getting Started
- [Quick Start](#quick-start)
- [Installation](#installation)
- [First Example](#first-example)

### Core Documentation
- [Application Guide](Application-guide) - Build production-ready error handling
- [Rust Error Handling Basics](Rust-error-handling-basics) - Foundation concepts
- [Patterns and Troubleshooting](Patterns-and-troubleshooting) - Best practices and solutions

### Features
- [Colored Terminal Output](Colored-Terminal-Output) - Professional CLI error visibility
  - [Terminal Detection Guide](Terminal-Detection-Guide) - How automatic detection works
  - [Color Scheme Reference](Color-Scheme-Reference) - Complete color mapping
  - [Integration Guide](Colored-Integration-Guide) - Using with tracing, log, and web frameworks
  - [Troubleshooting](Colored-Troubleshooting) - Common issues and solutions
  - [Migration Guide](Colored-Migration-Guide) - Upgrading from non-colored versions

### Reference
- [Masterror Error Handling](Masterror-error‐handling-wiki) - Complete reference

---

## Quick Start

`masterror` provides a stable, framework-agnostic error taxonomy for Rust applications. Perfect for:

- REST APIs (Axum, Actix Web)
- gRPC services (Tonic)
- CLI applications
- Libraries with clear error contracts

### Key Features

- **Type-safe error handling** - Categorize errors by kind (BadRequest, Unauthorized, Internal, etc.)
- **Machine-readable codes** - Attach structured error codes for clients
- **Framework integration** - First-class support for Axum, Actix Web, Tonic, and more
- **Rich context** - Preserve error chains without exposing internals to clients
- **Zero-cost abstractions** - Efficient stack-based storage with `Arc` for shared data

---

## Installation

Add to your `Cargo.toml`:

```toml
[dependencies]
masterror = "0.24"
```

For framework integration:

```toml
[dependencies]
masterror = { version = "0.24", features = ["axum"] }  # Axum support
masterror = { version = "0.24", features = ["actix"] } # Actix Web support
masterror = { version = "0.24", features = ["tonic"] } # gRPC/Tonic support
```

---

## First Example

```rust
use masterror::{AppError, AppErrorKind, AppResult};

fn validate_age(age: u32) -> AppResult<()> {
    if age < 18 {
        return Err(AppError::bad_request("Must be 18 or older"));
    }
    Ok(())
}

fn main() {
    match validate_age(16) {
        Ok(_) => println!("Valid!"),
        Err(e) => {
            // For users: clean, structured error
            println!("Error: {}", e.message);
            println!("Status: {}", e.status());

            // For developers: full context
            if let Some(context) = e.context() {
                eprintln!("Debug: {:?}", context);
            }
        }
    }
}
```

**Output:**
```
Error: Must be 18 or older
Status: 400
```

---

## Where to Go Next

- **New to Rust error handling?** Start with [Rust Error Handling Basics](Rust-error-handling-basics)
- **Building an API?** Read the [Application Guide](Application-guide)
- **Need patterns or troubleshooting?** Check [Patterns and Troubleshooting](Patterns-and-troubleshooting)
- **Want complete reference?** See [Masterror Error Handling](Masterror-error‐handling-wiki)

---

## Contributing

Found an issue or have suggestions?

- **Issues**: [GitHub Issues](https://github.com/RAprogramm/masterror/issues)
- **Discussions**: [GitHub Discussions](https://github.com/RAprogramm/masterror/discussions)
- **Documentation**: This Wiki accepts contributions!

---

## License

MIT OR Apache-2.0
