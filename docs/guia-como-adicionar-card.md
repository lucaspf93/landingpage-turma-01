# Guia — Como adicionar seu card na landing page

## 1. Abra o arquivo

```txt
index.html
```

---

## 2. Procure pela seção dos alunos

```html
<section id="alunos">
```

---

## 3. Procure o comentário

```html
<!-- COLE SEU CARD ABAIXO DESTA LINHA -->
```

---

## 4. Copie o modelo de card

```html
<article class="card-aluno">
  <img 
    src="https://github.com/SEU_USUARIO.png" 
    alt="Foto de perfil de SEU_NOME"
  >

  <h3>Seu Nome</h3>

  <p class="usuario-github">@seu-usuario</p>

  <p>
    Escreva aqui uma breve apresentação sobre você e por que entrou na mentoria.
  </p>

  <h4>Quero aprender:</h4>

  <ul class="lista-tecnologias">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
    <li>Git e GitHub</li>
  </ul>

  <a 
    href="https://github.com/SEU_USUARIO" 
    target="_blank" 
    class="botao-github"
  >
    Ver GitHub
  </a>
</article>
```

---

## 5. Altere as informações

Troque:

- `SEU_USUARIO`
- `SEU_NOME`
- Seu nome
- Seu usuário do GitHub
- Sua descrição
- Tecnologias que deseja aprender
- Link do GitHub

---

## 6. Salve o arquivo

Depois rode:

```bash
git status
git add .
git commit -m "feat: adiciona card do aluno seu nome"
git push origin sua-branch
```

---

## 7. Abra o Pull Request

No GitHub, clique em:

```txt
Compare & pull request
```

Preencha o título e a descrição do Pull Request.
