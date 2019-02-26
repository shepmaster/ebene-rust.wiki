# Getting the server started

- In one terminal, index some Rust source file(s) and start the backend

    ```
    cargo run --bin indexer examples/data/hello_world.rs > hello.index.json
    cargo run --bin server hello.index.json
    ```

- In another terminal, start the frontend

    ```
    cd ui
    yarn start
    ```

- Navigate to http://127.0.0.1:8080/
