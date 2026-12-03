# Seção Reconhecimento TNPS

Pacote com uma seção HTML responsiva de reconhecimento, incluindo as duas imagens fornecidas.

## Estrutura

```text
reconhecimento_tnps/
├── index.html
├── README.md
└── assets/
    ├── reconhecimento-fernando-detalhado.jpg
    └── reconhecimento-fernando.jpg
```

## Como visualizar

1. Extraia o arquivo ZIP.
2. Mantenha a pasta `assets` no mesmo diretório do `index.html`.
3. Abra `index.html` em um navegador.

## Como inserir na sua landing page

- Copie o bloco `<section class="recognition" ...>` do `index.html` para o ponto desejado da sua página.
- Copie também o conteúdo do bloco `<style> ... </style>` para o CSS da página (ou mantenha-o no `<head>`).
- Copie a pasta `assets` para o diretório do seu site, preservando os caminhos das imagens.
- Se sua landing page já tiver estilos globais, revise eventuais conflitos de nomes de classes.

## Personalização

- Título e texto: procure por `Reconhecimento TNPS` e `Valorização de resultados`.
- Nome, matrícula e supervisor: edite os textos dentro dos dois cartões e do rodapé.
- Imagens: substitua os arquivos dentro de `assets` mantendo os mesmos nomes, ou atualize os caminhos nos atributos `src`.

## Recursos

- Layout responsivo para desktop e celular.
- Cartões com imagens, identificação e destaque visual.
- Efeitos suaves ao passar o cursor, com respeito à preferência por movimento reduzido.
- HTML sem dependências externas.

## Observação

As duas imagens foram mantidas como enviadas. A primeira contém a mensagem de nota promotora em novembro; a segunda apresenta a identificação do técnico e da equipe.
