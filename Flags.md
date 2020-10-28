```
% iaido --help
  -b, --bootstrap strings       A list of bindings to bootstrap a configuration file with. The
                                syntax for a binding is localPort:remoteHost:remotePort (e.g.
                                8080:example.com:80). This flag may be repeated multiple times.
      --bootstrapAddr string    the local network address to bind to
      --check                   if true, check and print the configuration file and exit
  -c, --config string           the configuration file to load (default "iaido.yaml")
  -f, --force                   (bootstrap) overwrite any existing configuration file
  -h, --help                    display this message
      --reloadPeriod duration   how often to check the configuration file for changes (default 1s)
      --version                 print the version "v0.1.4" and exit
```