## Cargo
Most of the routes and functionality have cargo tests associated. To run these tests, use `cargo test -- --test-threads=1`. To run a specific test, like `get_todos`, run `cargo test --test get_todos -- --test-threads=1`.

## Insomnia API Collection

You can use our Insomnia collection for easier API testing. To import it into Insomnia:

1. Download the [Insomnia collection](tests/insomnia/api-test-collection).
2. Open Insomnia and go to `Application` > `Preferences` > `Data` > `Import Data`.
3. Choose `From File` and select the JSON file you downloaded.