# exe.dev Quickstart

## Boot

### mise

```shell
curl https://mise.run | sh
echo "eval \"\$(/home/exedev/.local/bin/mise activate bash)\"" >> ~/.bashrc￼￼
source ~/.bashrc
```


### Pi

```shell
mise use node@lts
npm install -g @mariozechner/pi-coding-agent
```

### GitHub

- <https://exe.dev/docs/faq/github-token>
- <https://github.com/settings/personal-access-tokens/new>

```shell
cat > github-token
gh auth login --with-token < github-token
gh auth setup-git
```

```shell
git add .
git commit -m "I'm Batman!"
git branch -M main
git push -u origin main
```

