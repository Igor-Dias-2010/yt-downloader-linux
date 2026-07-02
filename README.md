# 🎥 YT Downloader Linux

![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python&logoColor=white)
![yt-dlp](https://img.shields.io/badge/yt--dlp-Library-red)
![FFmpeg](https://img.shields.io/badge/FFmpeg-Enabled-007808?logo=ffmpeg&logoColor=white)
![JSON](https://img.shields.io/badge/JSON-Data-black?logo=json&logoColor=white)
![Git](https://img.shields.io/badge/Git-Version_Control-F05032?logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?logo=github&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Linux-yellow?logo=linux&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Multi--Distro-FCC624?logo=linux&logoColor=black)

Downloader simples e poderoso de vídeos do YouTube feito em Python.

## Como instalar

1. Clique em **Code** → **Download ZIP**.
2. Extraia o arquivo.

### Debian, Ubuntu, Linux Mint, Pop!\_OS, Zorin OS, Elementary OS e Kali Linux

```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt && echo 'Instalado com sucesso✅'
```

### Fedora

```bash
sudo dnf install -y python3 python3-pip

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt && echo 'Instalado com sucesso✅'
```

### Arch Linux, EndeavourOS e Manjaro

```bash
sudo pacman -S python python-pip

python -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt && echo 'Instalado com sucesso✅'
```

### openSUSE

```bash
sudo zypper install python313 python313-pip

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt && echo 'Instalado com sucesso✅'
```

> **Obs.:** Sempre que abrir um novo terminal para usar o programa, ative novamente o ambiente virtual:
>
> ```bash
> source .venv/bin/activate
> ```

## Executar o programa

**Abra um terminal da pasta do projeto**

### Debian, Ubuntu, Linux Mint, Pop!\_OS, Zorin OS, Elementary OS, Kali Linux, Fedora e openSUSE

```bash
python3 baixar_yt.py
```

### Arch Linux, EndeavourOS e Manjaro

```bash
python baixar_yt.py
```

## Como usar Cookies (para vídeos com restrição de idade, +18, privados, etc)

### Alguns vídeos não baixam normalmente porque exigem login. Para resolver isso:

1. Instale a extensão

```text
Get cookies.txt LOCALLY
```

ou baixe direto por [aqui](https://chromewebstore.google.com/detail/get-cookiestxt-locally/cclelndahbckbenkjhflpdbgdldlbecc) no Google Chrome.

2. Acesse o YouTube logado na sua conta.

3. Clique no ícone da extensão e selecione **Export**.

4. Salve o arquivo como `cookies.txt` na mesma pasta do programa.

5. No menu do programa, escolha a opção **7** para ativar os cookies.

**Para baixar vídeos normais não precisa fazer nada com cookies.**

---

## Instalação do FFmpeg (necessário para unir vídeo e áudio)

Para baixar vídeos na melhor qualidade, o programa utiliza o FFmpeg para unir o vídeo e o áudio em um único arquivo.

### Debian, Ubuntu, Linux Mint, Pop!\_OS, Zorin OS, Elementary OS e Kali Linux

```bash
sudo apt update
sudo apt install -y ffmpeg && echo 'Instalado com sucesso✅'
```

### Fedora

```bash
sudo dnf install -y ffmpeg && echo 'Instalado com sucesso✅'
```

### Arch Linux, EndeavourOS e Manjaro

```bash
sudo pacman -S ffmpeg && echo 'Instalado com sucesso✅'
```

### openSUSE

```bash
sudo zypper install ffmpeg && echo 'Instalado com sucesso✅'
```

## Verificar a instalação

```bash
ffmpeg -version
```

Se aparecer a versão do FFmpeg, está tudo pronto.

> **Sem o FFmpeg**, vídeos baixados na melhor qualidade poderão ser salvos em dois arquivos separados (um de vídeo e outro de áudio), em vez de um único arquivo `.mp4`.

---

## Instalar o Deno (recomendado)

O `yt-dlp` utiliza um runtime JavaScript para obter compatibilidade total com o YouTube. Sem ele, alguns vídeos podem não baixar corretamente.

### Todas as distribuições Linux

```bash
curl -fsSL https://deno.land/install.sh | sh
```

Adicione o Deno ao PATH da sessão atual:

```bash
export PATH="$HOME/.deno/bin:$PATH"
```

Para verificar se a instalação foi concluída corretamente, execute:

```bash
deno --version
```

Se aparecer a versão do Deno, está tudo pronto.

> **Sem o Deno**, alguns vídeos podem não baixar corretamente, alguns formatos podem ficar indisponíveis e avisos podem aparecer durante a execução do programa.
> **Obs.:** Para não precisar executar `export PATH="$HOME/.deno/bin:$PATH"` toda vez que abrir um novo terminal, adicione essa linha ao arquivo `~/.bashrc` ou `~/.zshrc` e reinicie o terminal.
