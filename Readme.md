# Markdown to HTML Converter

A blazing fast, minimalist command-line utility built in Rust that compiles Markdown files into static, production-ready HTML pages. Powered by `clap`, `pulldown-cmark`, and `maud`.

## Features

- **Fast Compilation**: Built on Rust's zero-cost abstractions for near-instant rendering.
- **GFM Support**: Includes GitHub Flavored Markdown extensions like strikethrough.
- **Type-Safe HTML**: Generates clean, compliant HTML5 boilerplate via compile-time templates.
- **Flexible Output**: Write directly to a file or stream the output straight to your terminal.

## Installation

Ensure you have the Rust toolchain installed, then clone the repository and build the project:

```bash
git clone [https://github.com/yourusername/md-to-html.git](https://github.com/yourusername/md-to-html.git)
cd md-to-html
cargo build --release