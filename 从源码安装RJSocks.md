环境要求
 - [Golang 1.9以上版本](https://golang.org/project/)
 - [GoPacket](https://github.com/google/gopacket) 安装步骤可参考http://www.cnblogs.com/tr3e/p/7137089.html
 - [WinPcap 4.1.0以上版本](https://www.winpcap.org/install/default.htm)

install.sh
```bash
$ go get github.com/akavel/rsrc
$ go get github.com/tr3ee/go-rjsocks/gui
$ cd %GOPATH%/src/github.com/tr3ee/go-rjsocks/gui
$ go env GOARCH
$ rsrc -manifest rjsocks.exe.manifest -o RJSocks.syso -ico resources/rjsocks.ico -arch YOUR_ARCH
$ go build -ldflags "-s -w -H windowsgui" -o RJSocks.exe
```
