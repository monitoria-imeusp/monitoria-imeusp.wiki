Esta página descreve uma série de roteiros e modelos a se seguirem ao usar git neste projeto.

1. [Comandos comuns](https://github.com/Kazuo256/monitoria-imeusp/wiki/Usando-git-no-projeto#comandos-comuns)
  1. [Começando uma nova estória](https://github.com/Kazuo256/monitoria-imeusp/wiki/Usando-git-no-projeto#come%C3%A7ando-uma-nova-est%C3%B3ria)
  2. [Continuando uma estória](https://github.com/Kazuo256/monitoria-imeusp/wiki/Usando-git-no-projeto#continuando-uma-est%C3%B3ria)
  3. [Interrompendo uma estória](https://github.com/Kazuo256/monitoria-imeusp/wiki/Usando-git-no-projeto#interrompendo-uma-est%C3%B3ria)
  4. [Terminando uma estória](https://github.com/Kazuo256/monitoria-imeusp/wiki/Usando-git-no-projeto#terminando-uma-est%C3%B3ria) 
2. [Commits](https://github.com/Kazuo256/monitoria-imeusp/wiki/Usando-git-no-projeto#commits)
3. [Usando `git rebase`](https://github.com/Kazuo256/monitoria-imeusp/wiki/Usando-git-no-projeto#usando-git-rebase)

1. Comandos comuns
==================

Idealmente, devemos entender o que cada comando faz para saber quando usá-los e porquê. Mas, para quem não tem experiência ainda, fornecemos algumas "receitas" aqui para facilitar a vida enquanto não a lógica por trás dos comandos não for assimilada.

Começando uma nova estória
--------------------------

Toda estória fica em uma _branch_ nova!

```bash
# Partindo da dev mais atualizada
git checkout dev
git pull
# Criando nova branch (nomes em inglês)
git checkout -b story_branch
```

Continuando uma estória
-----------------------

```bash
# Atualizando branches locais
git fetch
# Mudando para a branch da estória
git checkout story_branch
```

Interrompendo uma estória
-------------------------

Se é a primeira vez que você interrompe a estória, é preciso colocá-la no repositório remoto:

```bash
# Assumindo que você esteja na branch "story_branch"
git push -u origin story_branch
git checkout dev
```

Se a _branch_ já está no repositório remoto:

```bash
# Assumindo que você esteja na branch "story_branch"
git push
git checkout dev
```

Pode ser que nesse último caso o `push` seja recusado porque o repositório remoto tem uma versão mais nova. Nesse situação, você precisa primeiro fazer `pull` dessas novas mudanças, e depois fazer o `push`.

```bash
# Assumindo que você esteja na branch "story_branch"
# Usamos rebase para minimizar os conflitos.
git pull --rebase
```

Veja na seção "Usando `git rebase`" para mais detalhes sobre o que pode acontecer.

Terminando uma estória
----------------------

Como tudo é feito em _branches_, teoricamente usar `git pull` na **dev** é sempre seguro.

```bash
# Assumindo que você esteja na branch "story_branch"
git checkout dev
# Atualizando a dev
git pull
# Usando rebase na nossa branch
git checkout story_branch
git rebase dev
# Aqui se resolvem os eventuais conflitos, e depois fazemos o merge:
git checkout dev
git merge story_branch
git push
# Removendo a branch localmente, e depois remotamente
git branch -d story_branch
git push origin :story_branch
```

Veja na seção "Usando `git rebase`" para mais detalhes sobre o que pode acontecer.

2. Commits
==========

Os _commits_ do projeto seguem o formato abaixo. A língua usada é a mesma com que o trecho respectivo for descrito (por exemplo, "Título" deve ser escrito em português).

```
[branch_name] Título

Descrição

Signed off by: Nome Completo do Co-autor <email_coautor@gmail.com>
```

Quando o autor do _commit_ for o próprio dono da máquina, ele pode usar o comando normal:

```bash
git commit
```

Caso contrário, dever-se-á especificar o autor explicitamente:

```bash
git commit --author="Nome Completo Do Autor <email_autor@gmail.com>"
```

E a parte do `Signed off by` na mensagem de commit serve para os co-autores do commit deixarem sua assinatura. **Todos** os co-autores devem fazê-lo.

3. Usando `git rebase`
======================

WIP