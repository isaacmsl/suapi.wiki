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

Execute o comando:

`npm i`

## 3. Criando variáveis de ambiente

Na raiz do repositório, crie um arquivo chamado `.env` com o seguinte conteúdo:
```
MATRICULA=<SUAP_MATRICULA>
SENHA=<SUA_SENHA>
```

## 4. Testando funcionalidades existentes

Execute o comando:

`npm test`

Todos os testes devem resultar em sucesso. Caso algum teste falhe, verifique se sua matricula e senha estão corretas. Caso não resolva, por favor [crie uma nova issue](https://github.com/isaacmsl/suapi/issues/new) informando o que acontece.

## Você está pronto para contribuir

Agora que possui todo o ambiente de desenvolvimento necessário, você pode:

- [Idealizar novas funcionalidades](https://github.com/isaacmsl/suapi/issues/new?assignees=&labels=enhancement&template=funcionalidades.md&title=feat%3A+Funcionalidade+legal)
- [Desenvolver funcionalidades pendentes](https://github.com/isaacmsl/suapi/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement)
- [Resolver bugs](https://github.com/isaacmsl/suapi/issues?q=is%3Aissue+is%3Aopen+label%3Abug)
- [Quero propor uma refatoração de código](https://github.com/isaacmsl/suapi/issues/new?assignees=&labels=refactor&template=refatora--es.md&title=refactor%3A+Refatorando+bits)
- [Resolver refatorações de códigos pendentes](https://github.com/isaacmsl/suapi/issues?q=is%3Aissue+is%3Aopen+label%3Arefactor)