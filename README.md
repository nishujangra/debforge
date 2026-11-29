# debforge

Build `.deb` packages from binaries with one command. A thin wrapper around `dpkg-deb` with sane defaults.

## Install

```sh
wget https://github.com/nishujangra/debforge/releases/latest/download/debforge_1.0.0.deb
sudo dpkg -i debforge_1.0.0.deb
```

Or build from source:

```sh
git clone https://github.com/nishujangra/debforge.git
cd debforge
./build-debforge.sh
sudo dpkg -i debforge_1.0.0.deb
```

## Usage

```sh
debforge -name myapp -version 1.0.0 -arch amd64 -bin ./myapp -config ./config.yaml
```

Produces `myapp_1.0.0_amd64.deb`.

| Flag | Description |
|------|-------------|
| `-name` | Package name |
| `-version` | Package version |
| `-arch` | Target architecture |
| `-bin` | Path to binary |
| `-config` | Optional config file |
| `-maintainer` | Maintainer email (or `DEBFORGE_MAINTAINER`) |
| `-verbose` | Detailed output and package verification |
| `-no-cleanup` | Keep build directory |
| `-h, --help` | Show help |

See `man debforge` for details.

## License

[Apache 2.0](./LICENSE.md)
