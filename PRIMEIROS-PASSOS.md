# Primeiros passos: preparar o computador

Este guia é feito uma vez só.
Depois disso, para cada alteração no site, siga o [README.md](README.md).

## 1. Aceitar o convite

Entre na sua conta do GitHub, abra https://github.com/robmorais/itacareecolodge/invitations e clique em **Accept invitation**.

## 2. Instalar o git e o GitHub CLI

- **Mac:** no Terminal, rode `git --version`; se ele oferecer instalar as "ferramentas de linha de comando", aceite.
  Depois instale o GitHub CLI pelo instalador em https://cli.github.com.
- **Windows:** instale o git em https://git-scm.com/download/win (pode aceitar tudo no padrão) e o GitHub CLI em https://cli.github.com.

Feche e abra o terminal de novo depois de instalar.

## 3. Conectar ao GitHub

No terminal, rode:

```
gh auth login
```

Responda: **GitHub.com** → **HTTPS** → **Yes** (autenticar o git) → **Login with a web browser**.
Copie o código que aparecer, aperte Enter e cole o código na página que abrir no navegador.

## 4. Baixar o site

```
cd ~/Documents
gh repo clone robmorais/itacareecolodge
cd itacareecolodge
```

Abra a sua IA (Gemini CLI ou Claude Code) **dentro dessa pasta**.
Ela lê sozinha as regras do projeto (`GEMINI.md` e `CLAUDE.md`).

**Teste:** abra a pasta `Documents/itacareecolodge` e dê dois cliques em `index.html`.
O site deve abrir no navegador igual ao que está no ar.

Se algum passo der erro, cole a mensagem para a sua IA e peça ajuda.
