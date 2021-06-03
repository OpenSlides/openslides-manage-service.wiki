# Single and multiple instance deployment

The name of the manage client tool binary should be `openslides`. So one can type `openslides start ...` and get a running instance.

The tool should provide a way to create all necessary files for a deployment with Docker Compose including a shortcut to start everything with default values. And it should provide a way to create the necessary files for a deployment with Docker Swarm so that the hosting admin can use it for his instances (and you own tools and hooks around the manage tool).

## Docker Compose way

```
$ openslides start --address domain:port
```

Should look for a docker-compose.yml in config directory according to [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html) and use it.

If no docker-compose.yml was found, is is created with default values and uses inmemory.

The SSL certificate files should live in data directory according to [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html).

TODO: Secrets and SSL-certs also live inmemory if docker-compose.yml is inmemory?

```
$ openslides stop
```

Should stop a running OpenSlides instance using the same configuration files and thelike as for the start command.

```
$ openslides setup compose --address domain:port --cwd
```

Creates a docker-compose.yml and secrets in current working directory so the user can customize it and use `docker-compose up` to start the instance himself. The docker-compose.yml cannot be customized with environment variables. If someone wants to do this, he should do it by hand after the file is created.

```
$ openslides setup compose --address domain:port
```

The same as with `--cwd` but creates all files in directories according to [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html).


## Docker Swarm way

```
$ openslides setup swarm --path /path/to/my/dir
```

Creates a docker-stack.yml file and secrets in the given path. Uses a big list of environment variables so the hosting admin can create a more or less small file with environment variables and provide it to the manage tool.

TODO: What about SSL certs?
