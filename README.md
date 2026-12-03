# Seção Reconhecimento TNPS — imagens na raiz

Esta versão foi simplificada para publicar no GitHub: **as imagens ficam na mesma pasta do `index.html`**, sem a pasta `assets`.

## 1. Arquivos do projeto

Depois de extrair o ZIP, você verá:

```text
reconhecimento_tnps_raiz/
├── index.html
├── README.md
├── reconhecimento-fernando-detalhado.jpg
└── reconhecimento-fernando.jpg
```

É importante manter os quatro arquivos juntos na mesma pasta.

## 2. Como testar no celular ou computador

1. Extraia o ZIP.
2. Abra o arquivo `index.html` no navegador.
3. Se as imagens aparecerem, a estrutura está correta.

## 3. Como colocar no GitHub

1. Entre no seu repositório do site no GitHub.
2. Abra a página principal do repositório (a lista de arquivos).
3. Toque em **Add file** / **Adicionar arquivo** e escolha **Upload files** / **Enviar arquivos**.
4. Selecione `index.html`, `README.md`, `reconhecimento-fernando-detalhado.jpg` e `reconhecimento-fernando.jpg`.
5. Envie os arquivos para a mesma pasta onde está o `index.html` principal do seu site. Se o site já tem um `index.html`, **não o substitua sem antes integrar a seção**: copie o bloco `<section id="reconhecimento">...</section>` e os estilos CSS deste pacote para o arquivo principal.
6. Confirme em **Commit changes** / **Confirmar alterações**.

## 4. Como as imagens são chamadas no HTML

Como os arquivos ficam ao lado do HTML, o código usa apenas o nome:

```html
<img src="reconhecimento-fernando-detalhado.jpg" alt="Reconhecimento TNPS">
<img src="reconhecimento-fernando.jpg" alt="Reconhecimento TNPS">
```

Não escreva `assets/` antes do nome. O nome no `src` precisa ser idêntico ao nome do arquivo, incluindo hífens e extensão. No GitHub, letras maiúsculas e minúsculas também fazem diferença.

## 5. Como integrar à sua landing page que já existe

Se você já tem um site publicado:

1. Faça uma cópia de segurança do seu `index.html` atual.
2. Abra o `index.html` deste pacote e copie todo o bloco `<style> ... </style>` para o `<head>` do seu site.
3. Copie o bloco `<section class="recognition" id="reconhecimento"> ... </section>` para dentro do `<body>`, no ponto em que deseja mostrar a seção.
4. Envie as duas imagens para a mesma pasta do `index.html` principal.
5. Confira se os caminhos das imagens continuam exatamente como no exemplo acima.
6. Salve/commite as alterações e aguarde o GitHub Pages atualizar o site.

## 6. Link no menu da página

Para criar um link que leve até a seção, adicione no menu:

```html
<a href="#reconhecimento">Reconhecimento</a>
```

O atributo `id="reconhecimento"` já está na seção.

## 7. Alterar textos ou imagens

- Para trocar o nome, edite `Fernando Massahiro` no HTML.
- Para trocar matrícula, edite `Z688632`.
- Para trocar o supervisor, edite `Kaique`.
- Para trocar uma foto, envie a nova imagem para a mesma pasta e mantenha o nome atual, ou altere o valor do atributo `src` no HTML.

**Dica:** se o seu repositório já contém o site completo, não envie este `index.html` por cima do principal. Use as instruções da seção 5 para incorporar somente a seção de reconhecimento.
