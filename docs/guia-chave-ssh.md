# Guia — Criando chave SSH para o GitHub

## 1. Verificar se já existe uma chave SSH

```bash
ls ~/.ssh
```

Procure por arquivos como:

```txt
id_rsa.pub
id_ed25519.pub
```

---

## 2. Criar uma nova chave SSH

Substitua o e-mail pelo e-mail usado na conta do GitHub.

```bash
ssh-keygen -t ed25519 -C "seu-email@exemplo.com"
```

Pressione Enter para aceitar o local padrão.

---

## 3. Iniciar o agente SSH

No Linux, macOS ou Git Bash:

```bash
eval "$(ssh-agent -s)"
```

---

## 4. Adicionar a chave ao agente

```bash
ssh-add ~/.ssh/id_ed25519
```

---

## 5. Copiar a chave pública

No Linux, macOS ou Git Bash:

```bash
cat ~/.ssh/id_ed25519.pub
```

No Windows PowerShell:

```powershell
Get-Content ~/.ssh/id_ed25519.pub
```

Copie o conteúdo exibido.

---

## 6. Adicionar no GitHub

No GitHub:

```txt
Settings → SSH and GPG keys → New SSH key
```

Cole a chave pública e salve.

---

## 7. Testar conexão

```bash
ssh -T git@github.com
```

Se aparecer uma mensagem de autenticação bem-sucedida, está funcionando.
