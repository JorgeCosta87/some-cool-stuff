# Rust Projects Hub

A central repository that serves as a reference point for multiple Rust projects using git submodules. This repository contains no source code itself but provides organized access to various Rust learning projects and utilities.

## Project Structure

This repository uses git submodules to reference the following projects:

### 1. [rust-data-utils](./rust-data-utils)
**Repository**: [JorgeCosta87/rust-data-utils](https://github.com/JorgeCosta87/rust-data-utils)

A collection of utility functions and data structures implemented in Rust. This project focuses on common data manipulation tasks and reusable components for Rust development.

### 2. [rng-game](./rng-game)
**Repository**: [JorgeCosta87/RNG-Game](https://github.com/JorgeCosta87/RNG-Game)

A random number generation game implemented in Rust. This project demonstrates Rust's random number generation capabilities and interactive console applications.

### 3. [flash-grep](./flash-grep)
**Repository**: [JorgeCosta87/flash-grep](https://github.com/JorgeCosta87/flash-grep)

A fast grep-like text search utility written in Rust. This project showcases Rust's performance capabilities for text processing and file system operations.

### 4. [mini-chain-poh](./mini-chain-poh)
**Repository**: [JorgeCosta87/mini-chain-PoH](https://github.com/JorgeCosta87/mini-chain-PoH)

A minimal blockchain implementation with Proof of History (PoH) consensus mechanism. This project demonstrates advanced Rust concepts including cryptography, networking, and distributed systems.

## Getting Started

### Prerequisites
- Rust toolchain installed
- Git installed

### Cloning with Submodules
To clone this repository and all its submodules:

```bash
git clone --recursive <repository-url>
```

### Working with Submodules

#### Updating Submodules
To update all submodules to their latest commits:

```bash
git submodule update --remote
```

#### Updating Individual Submodules
To update a specific submodule:

```bash
git submodule update --remote <submodule-name>
```

#### Adding New Submodules
To add a new project as a submodule:

```bash
git submodule add <repository-url> <local-directory-name>
```

## Project Navigation

Each submodule is a complete, independent Rust project with its own:
- `Cargo.toml` configuration
- Source code in `src/` directory
- Documentation and README files
- Build and test scripts

Navigate to any submodule directory to work with that specific project:

```bash
cd <submodule-name>
cargo build
cargo run
cargo test
```

## Contributing

This hub repository serves as a central reference. For contributions to individual projects, please navigate to the specific submodule and follow the contribution guidelines in that project's repository.

## License

Each submodule maintains its own license. Please refer to the individual project repositories for licensing information.