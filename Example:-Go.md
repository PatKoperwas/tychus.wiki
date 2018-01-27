## Go Example
### Config
In the `.tychus.yml` config, make sure `enabled` is set to `true`. Add `.go` and other file types that you would like to trigger an application reload to the `extensions` list.

App Port is the port of your application. However, if you set `PORT` then `tychus` will pick that up and overwrite what is in the config (see example below).

```yaml
watch:
  extensions:
  - .go
  ignore:
  - node_modules
  - tmp
  - log
  - vendor
build:
  enabled: true
  build_command: "go build -i"
  bin_name: "tychus-bin"
  target_path: tmp/
proxy:
  enabled: true
  app_port: 4567
  proxy_port: 4000
  timeout: 10
```

### Running

```go
// main.go
package main

import (
    "fmt"
    "net/http"
)

func handler(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintf(w, "Hi there, I love %s!", r.URL.Path[1:])
}

func main() {
    http.HandleFunc("/", handler)
    http.ListenAndServe(":8080", nil)
}
```

```
$ tychus run ruby myapp.rb
[tychus] Starting: build [enabled], proxy [enabled]
[tychus] Proxing requests on port 4000 to 8080
[tychus] Build: Successful
```
Notice the line: `[tychus] Proxing requests on port 4000 to 8080`. Tychus is running as a proxy on port 4000, and forwarding those requests to the `go` server running on 8080. In your browser you can visit `http://localhost:4000/tychus` and the page should print out `Hi there, I love tychus!`

### Passing arguments to your binary
Let's modify our program to be more of a CLI. 

```go
func main() {
	args := os.Args[1:]
	if len(args) == 0 {
		log.Fatal("Need to pass an argument")
	}

	command := args[0]
	if command == "server" {
		http.HandleFunc("/", handler)
		http.ListenAndServe(":8080", nil)
	}
}
```

Now if we run `tychus run`, we get an error! We need to pass `server` as the first argument to the server to start.

```go
tychus run server

// If you need to pass options to your binary, there are a few ways to do it:
// Using --with
tychus run --with="-e development -q"

// Using -w (short for --with)
tychus run -w "-e development -q"

// Or just put the entire command in quotes
tychus run "arg another-arg -e development -q --extra-option=5"
```

### Build failures:
If your program fails to compile, the error is outputted to `stdout`. If you are running the proxy, it will also show up there.

```
$ curl localhost:4002/tychus
./main.go:14:2: syntax error: non-declaration statement outside function body
```
