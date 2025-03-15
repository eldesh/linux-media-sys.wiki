## Release Procedure

1. Read the [official document](https://doc.rust-lang.org/cargo/reference/publishing.html)
2. Place your API token in `~/.cargo/credentials.toml` with `cargo login`
3. (If publishing for the second time or later) Check the crate owners
    ```
    $ cargo owner --list
        Updating crates.io index
    eldesh (eldesh)
    ```
4. Create a release branch
    ```
    $ git checkout -b release/x.y.z
    ```
5. Bump up the version
    1. Update the `version` in `Cargo.toml`
    2. Run `cargo build` to update the `Cargo.lock`
6. Verify that tests pass
    ```
    $ cargo doc
    $ cargo test
    ```
7. Commit the updates
    ```
    $ git add -u . && git commit -m "Bump x.y.z"
    ````
8. Verify that packaging passes
    ```
    $ cargo package
    ```
9. Push the release branch
    ```
    $ git push origin release/x.y.z
    ```
10. Create a pull request and Merge the pull request
11. Create a new tag
    ```
    $ git tag vX.Y.Z
    ```
12. Clone the repository to a new working directory
    ```
    $ git clone file:///home/eldesh/linux-media-sys new-linux-media-sys
    $ cd new-linux-media-sys
    $ git checkout vX.Y.Z
    ```
13. Package in the new working directory
    ```
    new-linux-media-sys$ cargo package
    ```
14. Do a final check with a dry-run
    ```
    new-linux-media-sys$ cargo publish --dry-run
    ```
15. Publish the crate
    ```
    new-linux-media-sys$ cargo publish
    ```
16. Push the new tag to the remote repository
    ```
    new-linux-media-sys$ git push origin vX.Y.Z
    ```
17. :tada:
