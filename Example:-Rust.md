### Config
In the `.tychus.yml` config, make sure `enabled` is set to `true`. Add `.rs` and other file types that you would like to trigger an application reload to the `extensions` list.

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
  enabled: true
  build_command: "rustc main.rs"
  bin_name: "tychus-bin"
  target_path: ./
proxy:
  enabled: true
  app_port: 3000
  proxy_port: 4000
  timeout: 10
```

### Running
Here's a quick Hello World Rust program. Every time `main.rs` is saved, the program will get recompiled and run.
```rust
// main.rs
fn main() {
    println!("Hello World!");
}
```

```
$ tychus run
[tychus] Build: Successful
Hello World!

// User saves main.rs
[tychus] Build: Successful
Hello World!
```


### Passing arguments to your binary
Let's modify our program to print out all of the arguments passed to the binary (args[0] will be the binary name). 

```rust
use std::env;

fn main() {
	for argument in env::args() {
		println!("{}", argument);
	}
}
```

Now if we run `tychus run [list-of-args]`

```go
$ tychus run some arguments
[tychus] Build: Successful
.../rust/hello-world/tychus-bin
some
arguments

// If you need to pass options to your binary, there are a few ways to do it:
// Using --with
tychus run --with="-e development -q"

// Using -w (short for --with)
tychus run -w "-e development -q"

// Or just put the entire command in quotes
tychus run "arg another-arg -e development -q --extra-option=5"
```
