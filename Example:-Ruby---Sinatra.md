## Sinatra Example
### Config
In the `.tychus.yml` config, switch `enabled` to false (there's no build step in Ruby). Add the `.rb` and `.erb` extensions to watch for changes. (If you are using HAML or some other templating language, add those extensions). App Port is the port of your application (Sinatra defaults to 4567). However, if you set `PORT` then `tychus` will pick that up and overwrite what is in the config (see example below).

```yaml
watch:
  extensions:
  - .rb
  - .erb
  ignore:
  - node_modules
  - tmp
  - log
  - vendor
build:
  enabled: false
  build_command: ""
  bin_name: ""
  target_path: tmp/
proxy:
  enabled: true
  app_port: 4567
  proxy_port: 4000
  timeout: 10
```

### Running

```ruby
# myapp.rb
require 'sinatra'

get '/' do
  'Hello world!'
end
```

Because there is no build step, `tychus` will execute whatever comes after `tychus run` whenever a filesystem change occurs. When `myapp.rb` is saved, the current server process is shutdown and a new process is spawned.

```
tychus run ruby myapp.rb
```

If you want to pass flags to `sinatra` (like `-e` for env) there are a few ways to do it. 

```go
// Using --with
tychus run ruby myapp.rb --with="-e development"

// Using -w (short for --with)
tychus run ruby myapp.rb -w "-e development"

// Or just put the entire command in quotes (option parsing is hard)
tychus run "ruby myapp.rb -e development -q"
```

As mentioned above, you can set `PORT` and tychus will pick up that change (so you don't need to modify your config).

```
$ PORT=3005 tychus run ruby myapp.rb

[tychus] Starting: build [disabled], proxy [enabled]
[tychus] Proxing requests on port 4000 to 3005
...
== Sinatra (v2.0.0) has taken the stage on 3005 for development with backup from WEBrick
[2018-01-27 09:28:29] INFO  WEBrick::HTTPServer#start: pid=86075 port=3005


```

### Making Requests
```
[tychus] Starting: build [disabled], proxy [enabled]
[tychus] Proxing requests on port 4000 to 4567
[2018-01-27 09:28:29] INFO  WEBrick 1.3.1
[2018-01-27 09:28:29] INFO  ruby 2.4.1 (2017-03-22) [x86_64-darwin16]
== Sinatra (v2.0.0) has taken the stage on 4567 for development with backup from WEBrick
[2018-01-27 09:28:29] INFO  WEBrick::HTTPServer#start: pid=86075 port=4567
```

Notice the line: `[tychus] Proxing requests on port 4000 to 4567`. Tychus is running as a proxy on port 4000, and forwarding those requests to the `sinatra` server running on 4567. In your browser you can visit `http://localhost:4000` and the page should print out `Hello World`

### Using with [Foreman](https://github.com/ddollar/foreman) or other Procfile managers
As mentioned above, tools like `foreman` that automatically set the `PORT` for you work just fine. Here's an example Procefile:

```
web: tychus run ruby myapp.rb
```

