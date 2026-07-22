## COMANDOS DE TERMINAL/LINUX

- cd -> se movimentar, entrar ou sair de pastas.
  cd .. -> voltando uma pasta
  cd <nome_da_pasta> -> vai para a pasta selecionada
- echo -> escrever um conteudo ( >> ) criação de um arquivo
- ls -> mostrar tudo que tem dentro da pasta;
- clear / cls -> limpar o terminal

## COMANDOS DE CONFIGURAÇÃO INICIAL DO GIT:

`git config --global user.name "Your Name"`

`git config --global user.email "you@example.com"`

## COMANDOS DE USO DO GIT

- `git init` -> inicializa o gerenciamento do git no projeto
- `git status` -> lista os estados dos arquivos
- `git add` -> adiciona arquivos (ou tudo (git add .) no rastreio (estado A)
- `git commit -m "texto aqui"` -> põe a legenda no conjunto de mudança para facilitar a rastreabilidade
- `git push` -> envia para o repositorio (Github)
- `git pull` -> pega as mudanças do repositorio (remoto) e traz para a sua maquina (local)
- `git clone <link_do_repositorio>` -> clonar um projeto que você ainda não tem

### ESTADOS DO GIT:

- U -> Untracked - arquivo é novo para o git, não está rastreado.
- A -> Added - agora o git conhece o arquivo, ele vai ser rastreado.
- M -> Modified - o git identificou que houve uma alteração no arquivo.
