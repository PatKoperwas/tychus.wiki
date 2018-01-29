### Config
With Cargo, Rust projects can skip the build step since `cargo run` neatly bundles compiling with running into a single command.

In the `.tychus.yml` config, make sure `enabled` is set to `false`. Add `.rs` and other file types that you would like to trigger an application reload to the `extensions` list.

App Port is the port of your application. However, if you set `PORT` then `tychus` will pick that up and overwrite what is in the config (see example below).

```yaml
watch:
  extensions:
  - .rs
  ignore:
  - node_modules
  - tmp
  - log
  - vendor
build:
  enabled: false
  build_command: ""
  bin_name: ""
  target_path: .
proxy:
  enabled: true
  app_port: 3000
  proxy_port: 4000
  timeout: 10
```

### Running
Here's a quick server that just returns "Hello World".
```rust
// src/main.rs
extern crate iron;

use iron::prelude::*;
use iron::status;

fn main() {
    fn hello_world(_: &mut Request) -> IronResult<Response> {
        Ok(Response::with((status::Ok, "Hello World from Tychus!")))
    }

    Iron::new(hello_world).http("localhost:3000").unwrap();
}
```

Since the build step is disabled, we can just have `tychus` run `cargo run` after every filesystem change.

```
$ tychus run cargo run

$ tychus run cargo run
[tychus] Starting: build [disabled], proxy [enabled]
[tychus] Proxing requests on port 4000 to 3000
   Compiling httptest v0.1.0 (file:///.../rust/hello)
    Finished dev [unoptimized + debuginfo] target(s) in 3.46 secs
     Running `target/debug/hello`
```

Notice the line: [tychus] Proxing requests on port 4000 to 3000. Tychus is running as a proxy on port 4000, and forwarding those requests to the go server running on 3000. In your browser you can visit http://localhost:4000 and the page should print out `Hello World from Tychus!`

### Build failures:
If your program fails to compile, the error is outputted to `stdout`. If you are running the proxy, it will also show up there.

```
$ curl http://localhost:4000

   Compiling httptest v0.1.0 (file:///.../rust/hello)
error: unexpected close delimiter: `}`
  --> src/main.rs:12:1
   |
12 | }
   | ^

error: Could not compile `hello`.

To learn more, run the command again with --verbose.
```
