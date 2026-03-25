# wcfLink-GUI

`wcfLink-GUI` 是 [wcfLink](https://github.com/lich0821/wcfLink) 的桌面应用。

## 本地构建

```bash
cd /path/to/wcfLink-GUI
go mod download
wails build
```

调试构建：

```bash
cd /path/to/wcfLink-GUI
go mod download
wails build -debug
```

桌面开发：

```bash
cd /path/to/wcfLink-GUI
go mod download
wails dev
```
## FAQ
1. mac 怎么过签名？
```
sudo xattr -d com.apple.quarantine "/path/to/wcfLink.app"
```
