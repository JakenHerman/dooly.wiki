## Prerequisites
To get set up developing on Dooly, you'll need Rust:

```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

You'll also need a few global packages installed:

```bash
cargo install diesel_cli --no-default-features --features sqlite
```

## Database setup
Next, you'll need to set up your database. See [Database Setup + Management](https://github.com/JakenHerman/dooly/wiki/Database-Setup---Management) for this.

## Running the server
To run the Rocket server, run `cargo run`.

## Testing
Tests are provided in `tests/`. To run them, use `cargo test`.