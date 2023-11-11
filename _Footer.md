## Налаштування середовища розробки під Windows та VSCode
- [Linux for Windows: WSL command](https://learn.microsoft.com/en-us/windows/wsl/install):  
```bash
wsl --install
```  
- В в vscode підключити [відповідний плагін](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode):
```bash
apt-get update
apt-get install wget ca-certificates
code .
```  
- Встановлюємо та наслаштовуємо [Git](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-git)
```bash
sudo apt-get install git
git config --global user.name "Vitalii Umanets"
git config --global user.email "vit@i.ua"
git config --global init.defaultBranch main
```  


4. Встановлюємо компілятор Go:  

```bash
wget https://go.dev/dl/go1.21.3.linux-amd64.tar.gz
sudo -s
rm -rf /usr/local/go && tar -C /usr/local -xzf go1.21.3.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin
go version
```
`go version go1.21.3 linux/amd6`

5. Встановлюємо всі тулзи, що можуть стати в нагоді: 
`Ctr+Shift+P` -> `Go: Install/Update Tools`

