## Release Rust client
### Github Release 
1. Bump up crate versions and update links, README, CHANGELOG and examples. Cut a pull request that is just for the release. 
2. After the pull request is merged, tag the commit and make the release on Github.
3. Upload cli binaries to the release, namely `controller/cli` and `src/cli`.

### Crate.io release
1. Make sure no path dependencies exist in `Crago.toml` files.
2. Make sure there is no uncommitted changes.
3. Publish sub-crate first, you can use `cargo publish --dry-run` to check if there is any error.
4. Publish the Pravega rust client.

## Release Python client
TBD