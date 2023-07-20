# How to start using SEEKR

Seekr is easy to setup.
If you run into any issues during the installation, read the troubleshooting page in the wiki.

## Requirements

* [Go](https://go.dev/dl/)
* [TypeScript](https://www.typescriptlang.org/download)

### Windows
Download and run the latest executable file [here](https://github.com/seekr-osint/seekr/releases/latest).

### Windows (unstable)
Make sure to install TypeScript and Go.
To install seekr on windows simply run:
```sh
git clone https://github.com/seekr-osint/seekr
cd seekr
go generate ./...
tsc --project web
go run main.go
```

### Docker
```sh
docker pull ghcr.io/seekr-osint/seekr:latest
docker run -p 8569:8569 ghcr.io/seekr-osint/seekr:latest
```

### Linux (stable)
Download the latest stable binary [here](https://github.com/seekr-osint/seekr/releases/latest)

### Linux (unstable)
To install seekr on linux simply run:
```sh
git clone https://github.com/seekr-osint/seekr
cd seekr
go generate ./...
tsc --project web
go run main.go
```

### Run on NixOS
Seekr is build with NixOS in mind and therefore supports nix flakes.
To run seekr on NixOS run following commands.
```sh
nix shell github:seekr-osint/seekr
seekr
```

Now open [the web interface](http://localhost:8569/web/) in your browser of choice.
If the default port (8569) is occupied, the next possible port is used.

Now you are all set!<br>
On the next pages you will see how to use SEEKR.