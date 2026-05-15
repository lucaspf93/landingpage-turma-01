# Landing Page da Turma — Mentoria Dev

Este projeto faz parte da aula inaugural da mentoria de desenvolvimento.

A proposta é criar uma landing page colaborativa da turma. Cada aluno deverá adicionar seu próprio card com informações pessoais, objetivo de aprendizado e dados públicos vindos do GitHub.

A aula foi pensada para unir prática técnica com colaboração real, usando GitHub, Git, chave SSH, HTML e consumo de API.

---

## Objetivo principal

Cada aluno vai:

1. Criar conta no GitHub.
2. Colocar uma foto no perfil do GitHub.
3. Configurar Git localmente.
4. Criar uma chave SSH.
5. Adicionar a chave SSH ao GitHub.
6. Fazer fork do projeto principal.
7. Clonar o próprio fork.
8. Criar uma branch.
9. Adicionar seu card na landing page.
10. Usar a API pública do GitHub para carregar a foto de perfil.
11. Fazer commit e push.
12. Abrir um Pull Request para o repositório principal.

---

## Conceitos trabalhados

Durante esta aula, os alunos terão contato com:

- GitHub
- Git
- SSH
- Repositório remoto
- Fork
- Clone
- Branch
- Commit
- Push
- Pull Request
- HTML
- Estrutura básica de projeto
- API pública
- `fetch`
- Manipulação simples do DOM
- Colaboração em projeto real

---

## Arquitetura de pastas sugerida

```txt
landing-page-turma/
│
├── index.html
├── README.md
├── .gitignore
│
├── src/
│   ├── assets/
│   │   ├── images/
│   │   │   ├── logo.svg
│   │   │   └── banner-placeholder.png
│   │   │
│   │   └── icons/
│   │       └── github.svg
│   │
│   ├── styles/
│   │   └── style.css
│   │
│   └── scripts/
│       └── README.md
│
└── docs/
    ├── guia-git-github.md
    ├── guia-chave-ssh.md
    └── guia-como-adicionar-card.md
```

---

## Explicação das pastas

### `index.html`

Arquivo principal da landing page.

Nesta primeira aula, ele concentra:

- Estrutura HTML da página.
- CSS temporário dentro da própria página.
- JavaScript com `fetch` dentro da própria página.
- Exemplo de card manual.
- Exemplo de card usando API do GitHub.

A escolha de deixar tudo dentro do HTML nesta etapa é proposital: facilita o primeiro contato dos alunos com a estrutura da página antes de separar CSS e JavaScript em arquivos próprios.

---

### `src/assets/images`

Pasta reservada para imagens do projeto.

Exemplos:

- Logo da mentoria.
- Banner da turma.
- Imagens genéricas.
- Placeholders.

---

### `src/assets/icons`

Pasta reservada para ícones.

Exemplos:

- Ícone do GitHub.
- Ícone do LinkedIn.
- Ícone de e-mail.
- Ícones decorativos.

---

### `src/styles`

Pasta onde futuramente ficará o CSS da aplicação.

Nesta primeira aula, o arquivo `style.css` existe apenas como preparação para a evolução do projeto.

Nas próximas aulas, os alunos podem mover os estilos do `index.html` para:

```txt
src/styles/style.css
```

---

### `src/scripts`

Pasta onde futuramente ficará o JavaScript separado.

Nesta primeira aula, o JavaScript fica dentro do `index.html`.

Nas próximas aulas, o script pode ser movido para:

```txt
src/scripts/main.js
```

---

### `docs`

Pasta de documentação do projeto.

Ela contém guias auxiliares para os alunos, como:

- Como configurar Git e GitHub.
- Como criar chave SSH.
- Como adicionar o próprio card.

---

## Como rodar o projeto

Como o projeto é feito apenas com HTML, CSS e JavaScript puro, não precisa instalar dependências.

Basta abrir o arquivo abaixo no navegador:

```txt
index.html
```

Também é possível usar a extensão Live Server no VS Code para abrir a página em modo local.

---

## API utilizada

Este projeto utiliza a API pública do GitHub.

Formato da URL:

```txt
https://api.github.com/users/USUARIO_DO_GITHUB
```

Exemplo:

```txt
https://api.github.com/users/octocat
```

Essa API retorna dados públicos do usuário, como:

- Nome.
- Usuário.
- Foto de perfil.
- Bio.
- Link do perfil.
- Quantidade de repositórios públicos.

No projeto, usamos principalmente:

```js
dados.avatar_url
dados.name
dados.login
dados.bio
dados.html_url
```

---

## Exemplo de uso do fetch

```js
const usuarioGithub = "octocat";

const urlApiGithub = `https://api.github.com/users/${usuarioGithub}`;

fetch(urlApiGithub)
  .then(function (resposta) {
    return resposta.json();
  })
  .then(function (dados) {
    console.log(dados);
  })
  .catch(function (erro) {
    console.error("Erro ao buscar dados do GitHub:", erro);
  });
```

---

## Card que cada aluno pode copiar

Cada aluno pode copiar este modelo e alterar com suas próprias informações:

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

## Onde adicionar o card

No arquivo `index.html`, procure este comentário:

```html
<!-- COLE SEU CARD ABAIXO DESTA LINHA -->
```

Cole o seu card logo abaixo dele.

---

## Fluxo da aula inaugural

### Parte 1 — Apresentação do projeto

Explique aos alunos:

> Hoje não vamos apenas assistir aula. Vamos começar um projeto real, com GitHub, branch, commit, push e Pull Request.

Mostre a landing page e explique que cada aluno será responsável por adicionar o próprio card.

---

### Parte 2 — Criar conta no GitHub

Cada aluno deve criar sua conta no GitHub.

Recomendações:

- Usar um e-mail real.
- Escolher um username profissional.
- Colocar uma foto.
- Preencher uma bio simples.

Exemplo de bio:

```txt
Estudante de desenvolvimento web | HTML, CSS, JavaScript | Em formação na Mentoria Dev
```

---

### Parte 3 — Configurar Git local

```bash
git config --global user.name "Nome Sobrenome"
git config --global user.email "email@exemplo.com"
```

Verificar configuração:

```bash
git config --global --list
```

---

### Parte 4 — Criar chave SSH

```bash
ssh-keygen -t ed25519 -C "email@exemplo.com"
```

Pressione Enter para aceitar o local padrão.

Depois copie a chave pública:

```bash
cat ~/.ssh/id_ed25519.pub
```

No Windows PowerShell, pode usar:

```powershell
Get-Content ~/.ssh/id_ed25519.pub
```

Adicionar no GitHub:

```txt
Settings → SSH and GPG keys → New SSH key
```

Testar conexão:

```bash
ssh -T git@github.com
```

---

### Parte 5 — Fazer fork do projeto

O mentor cria o repositório principal, por exemplo:

```txt
mentoria-dev/landing-page-turma
```

Cada aluno acessa esse repositório e clica em:

```txt
Fork
```

Depois clona o próprio fork:

```bash
git clone git@github.com:USUARIO/landing-page-turma.git
```

---

### Parte 6 — Criar branch

```bash
cd landing-page-turma
git checkout -b aluno/nome-sobrenome
```

Exemplo:

```bash
git checkout -b aluno/joao-silva
```

---

### Parte 7 — Editar o HTML

O aluno deve abrir o arquivo:

```txt
index.html
```

Depois deve procurar:

```html
<!-- COLE SEU CARD ABAIXO DESTA LINHA -->
```

E colar seu próprio card.

---

### Parte 8 — Commit e push

```bash
git status
git add .
git commit -m "feat: adiciona card do aluno nome sobrenome"
git push origin aluno/nome-sobrenome
```

---

### Parte 9 — Abrir Pull Request

No GitHub, o aluno deve clicar em:

```txt
Compare & pull request
```

Título sugerido:

```txt
feat: adiciona card do aluno Nome Sobrenome
```

Descrição sugerida:

```md
## O que foi feito?

- Adicionado card do aluno Nome Sobrenome.
- Incluído link do perfil GitHub.
- Incluída lista de tecnologias que deseja aprender.

## Checklist

- [ ] Meu card está dentro da seção de alunos.
- [ ] Meu link do GitHub está funcionando.
- [ ] Minha imagem está carregando corretamente.
- [ ] Fiz commit em uma branch separada.
```

---

## Regras de contribuição

1. Não apagar cards de outros alunos.
2. Não alterar a estrutura principal da página sem orientação.
3. Cada aluno deve criar apenas um card.
4. O card deve ficar dentro da seção `#alunos`.
5. O nome da branch deve seguir o padrão:

```bash
aluno/nome-sobrenome
```

6. O commit deve seguir o padrão:

```bash
feat: adiciona card do aluno nome sobrenome
```

7. O Pull Request deve explicar brevemente o que foi alterado.

---

## Sugestão de condução da aula

1. Mostrar a landing page pronta.
2. Explicar que todos vão contribuir no mesmo projeto.
3. Criar conta no GitHub.
4. Configurar Git e SSH.
5. Fazer fork e clone.
6. Cada aluno cria sua branch.
7. Cada aluno adiciona seu card.
8. Fazer commit, push e Pull Request.
9. Fazer merge ao vivo de alguns PRs.
10. Fechar mostrando a landing page crescendo com os cards da turma.

---

## Evolução para próximas aulas

### Aula 1 — GitHub, Git, SSH e HTML

Entrega:

```txt
Card pessoal do aluno na landing page.
```

---

### Aula 2 — CSS

Entrega:

```txt
Melhorar visual da landing page.
```

Conteúdo:

- Seletores.
- Classes.
- Cores.
- Flexbox.
- Grid.
- Responsividade.

---

### Aula 3 — JavaScript

Entrega:

```txt
Mover o script do HTML para src/scripts/main.js.
```

Conteúdo:

- Variáveis.
- Funções.
- DOM.
- Eventos.
- Fetch.

---

### Aula 4 — API do GitHub

Entrega:

```txt
Cards dinâmicos gerados a partir de uma lista de usuários.
```

Exemplo futuro:

```js
const alunos = ["usuario1", "usuario2", "usuario3"];
```

---

### Aula 5 — Deploy

Entrega:

```txt
Publicar a landing page no GitHub Pages ou Vercel.
```

---

## Mensagem final para a turma

A proposta desta aula é mostrar que desenvolvimento não é apenas escrever código.

Desenvolver envolve:

- Entender um problema.
- Organizar arquivos.
- Colaborar com outras pessoas.
- Versionar código.
- Documentar mudanças.
- Testar.
- Melhorar continuamente.

Ao final da aula, cada aluno terá participado de um projeto real, colaborativo e versionado.
