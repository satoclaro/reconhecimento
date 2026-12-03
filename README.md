# Seções de Reconhecimento e Depoimentos — Landing Page

Este pacote contém o código HTML/CSS/JS responsivo e as 6 imagens organizadas para integrar as seções **Reconhecimento** e **Depoimentos** na sua Landing Page.

## Estrutura de Arquivos

```text
reconhecimento_depoimentos/
├── index.html                 # Página completa com estilos, seções e lightbox
├── README.md                  # Este guia de integração
└── img/
    ├── reconhecimento-1.jpg   # Foto 1: Técnico Destaque - Nota Promotora no TNPS
    ├── reconhecimento-2.jpg   # Foto 2: Nota Promotora em Novembro
    ├── reconhecimento-3.png   # Foto 3: Campanha CSR | Claro - Técnico Nota 10
    ├── depoimento-1.jpg       # Foto 4: Pesquisa NPS Nota 10 com comentário do cliente
    ├── depoimento-2.jpg       # Foto 5: Avaliação direta do técnico (Nota 10)
    └── depoimento-3.jpg       # Foto 6: Atributos elogiados (Conhecimento, Limpeza e Organização)
```

## Como Integrar na sua Landing Page Existente

1. **Copie a pasta `img/`**: Coloque os arquivos da pasta `img/` no diretório de imagens do seu projeto (ou no mesmo diretório do seu `index.html`).
2. **Copie o CSS**: Copie o conteúdo da tag `<style>` do arquivo `index.html` para o seu arquivo CSS principal (ex.: `style.css`). Caso sua página já utilize tema escuro, ajuste apenas as variáveis em `:root` se necessário.
3. **Copie o HTML das Seções**:
   - Copie o bloco `<section id="reconhecimento">...</section>` para a primeira parte desejada.
   - Copie o bloco `<section id="depoimentos">...</section>` logo abaixo.
   - Copie a `<div id="lightbox">...</div>` e a tag `<script>...</script>` antes do fechamento de `</body>` para manter o recurso de clique para ampliar as fotos.
4. **Menu de Navegação**: Adicione os links âncora no seu menu:
   ```html
   <a href="#reconhecimento">Reconhecimento</a>
   <a href="#depoimentos">Depoimentos</a>
   ```
