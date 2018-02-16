> ## Remove Xcode
* **Remove app**
```
$ rm -rf /Application/Xcode.app
```
* **Remove the rest of Xcode files**
```
$ rm -rf ~/Library/Developer/
```
* **Remove Xcode application caches**
```
$ rm -rf ~/Library/Caches/com.apple.dt.Xcode/*
```
> ## Install Standalone Command Lines Developer Tools
```
$ xcode-select --install
```
> ## Update Xcode's path
```
$ sudo xcode-select --switch /Library/Developer/CommandLineTools
```
> ## Install Homebrew
```
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
> ## Test Homebrew
```
$ brew doctor
```