# Getting the server started

- In one terminal, index some Rust source file(s) and start the backend

    ```
    cargo run --bin indexer examples/data/hello_world.rs > self.json
    cargo run --bin server
    ```

- In another terminal, start the frontend

    ```
    cd ui
    yarn start
    ```

- Navigate to http://127.0.0.1:8080/

- Enter a query

    If your code has a main function, a good starting place is:

    **Query**

    ```
    Containing
      Layer "function"
      Term "ident" "main"
    ```

    **Highlight**

    ```
    Term "ident" "main"
    ```


