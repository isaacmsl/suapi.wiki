## Requisitos

- [Node.js](https://nodejs.org/pt-br/)
- Ferramenta Git
    - Linux - `sudo apt install git`
    - Windows - [Git for Windows](https://gitforwindows.org/)

## 1. Clonando o repositório

- git CLI

`git clone https://github.com/isaacmsl/suapi.git`

- Github CLI

`gh repo clone isaacmsl/suapi`

## 2. Instalando dependências

- NPM

`npm i`

- Yarn

`yarn`

## 3. Criando variáveis de ambiente

Na raiz do repositório, crie um arquivo chamado `.env` com o seguinte conteúdo:
```
MATRICULA=<SUAP_MATRICULA>
SENHA=<SUA_SENHA>
```