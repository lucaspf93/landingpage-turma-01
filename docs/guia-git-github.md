# Guia — Git e GitHub para a aula inaugural

## O que é Git?

Git é uma ferramenta de versionamento de código.

Ele permite registrar alterações feitas em arquivos ao longo do tempo.

Com Git, conseguimos saber:

- O que foi alterado.
- Quem alterou.
- Quando alterou.
- Por que alterou.
- Como voltar para uma versão anterior.

---

## O que é GitHub?

GitHub é uma plataforma online onde podemos hospedar repositórios Git.

Ele permite:

- Salvar código na nuvem.
- Trabalhar em equipe.
- Fazer fork de projetos.
- Criar Pull Requests.
- Revisar código.
- Documentar projetos.

---

## Configurar nome e e-mail no Git

```bash
git config --global user.name "Nome Sobrenome"
git config --global user.email "email@exemplo.com"
```

Verificar configuração:

```bash
git config --global --list
```

---

## Clonar um repositório

```bash
git clone git@github.com:USUARIO/landing-page-turma.git
```

---

## Criar uma branch

```bash
git checkout -b aluno/nome-sobrenome
```

---

## Verificar alterações

```bash
git status
```

---

## Adicionar arquivos para commit

```bash
git add .
```

---

## Criar commit

```bash
git commit -m "feat: adiciona card do aluno nome sobrenome"
```

---

## Enviar para o GitHub

```bash
git push origin aluno/nome-sobrenome
```

---

## Abrir Pull Request

Depois do push, acesse o GitHub e clique em:

```txt
Compare & pull request
```
