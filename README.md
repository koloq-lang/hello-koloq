# hello

The example application of the Koloq **staging** index
(<https://index-staging.koloq.org/>): a greeting, published by pull request,
signed, and installed with `kqapp`.

```sh
kqapp run hello --index https://index-staging.koloq.org/ -- Ada     # Hello, Ada!
kqapp install hello --index https://index-staging.koloq.org/
HELLO_NAME=Ada hello
```

`HELLO_NAME` (default `world`) says whom to greet; the first argument wins over it.

## License

Licensed under either of the MIT license (`LICENSE-MIT`) or the Apache License, version 2.0
(`LICENSE-APACHE`), at your option.
