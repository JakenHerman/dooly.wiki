To get set up developing on Dooly, you'll need Rust:

```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

You'll also need a few global packages installed:

```bash
cargo install diesel_cli --no-default-features --features sqlite
```

Next, you'll need to set up your database. See Database for this.