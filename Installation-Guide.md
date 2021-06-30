# Requirements
- Golang ([Windows installer](https://linkify.me/J1128Sz))
- Golang ([Download](https://golang.org/dl/))
- Git ([Tutorial/Download](https://www.atlassian.com/git/tutorials/install-git))
- GoModules enabled ([Tutorial](https://www.kablamo.com.au/blog/2018/12/10/just-tell-me-how-to-use-go-modules))
# Downloading

### Linux/OSX

GoCryptoTrader is built using [Go Modules](https://github.com/golang/go/wiki/Modules) and requires Go 1.11 or above
Using Go Modules you now clone this repository **outside** your GOPATH

```bash
git clone https://github.com/thrasher-/gocryptotrader.git
cd gocryptotrader
go build
mkdir ~/.gocryptotrader
cp config_example.json ~/.gocryptotrader/config.json
```

### Windows

```bash
git clone https://github.com/thrasher-/gocryptotrader.git
cd gocryptotrader
go build
copy config_example.json %APPDATA%\GoCryptoTrader\config.json
```

+ Make any neccessary changes to the `config.json` file.
+ Run the `gocryptotrader` binary file inside your GOPATH bin folder.
# Installing
Running `go install` or `go build` from the directory will output an executable gocryptotrader file.

# First Run
You will be prompted whether you want to encrypt your config:
![](https://i.imgur.com/dprtBtW.png)
You will be prompted how you want to handle time sync issues:
![](https://i.imgur.com/L6zdluA.png)
After that, the application will run and you will receive exchange data output:
![](https://i.imgur.com/NIZAu1T.png)
**Done!**