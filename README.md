# Rodar [sharelatex (overleaf)](https://github.com/overleaf/overleaf) com suporte ao bibier

> [Solução para o problema do mongo](https://github.com/overleaf/toolkit/issues/67#issuecomment-946207171)

## Acessar depois de instalar

É necessário fazer o setup da aplicação para conseguir usar. Esse setup é feito acessando a url <http:/localhost/launchpad> (ou substitua localhost pelo IP em questão)

## [Problema de compilação do pdf](https://github.com/overleaf/overleaf/issues/1354#issuecomment-2885290997)

## É necessário executar no terminal do container do sharelatex o comando

```bash
cd /usr/local/texlive/2025/bin/x86_64-linux
tlmgr path add
biber --version
```

## Imagem já pronta para uso

Eu utilizei uma imagem com vários pacotes já instalados que me poupou um certo tempo. A imagem utilizada pode ser encontrada no repositório docker: <https://hub.docker.com/r/bilpapster/sharelatex-on-steroids>
