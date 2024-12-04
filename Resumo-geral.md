Wiki do Site "Portfólio - Beatriz Oliveira"
1. HTML (Estrutura do Site)
O HTML organiza o site em quatro seções principais:

Header (Cabeçalho): Navegação com links como "Sobre mim" e "Trabalhos".
Intro: Apresentação com foto de perfil, nome e descrição.
Works (Trabalhos): Galeria com três exemplos de projetos, cada um com imagem, título e descrição.
Contact: Formulário simples com campos de nome, e-mail e mensagem.
Trecho Importante (Link do CSS):

html
Copiar código
<head>
    <link rel="stylesheet" href="styles.css">
</head>
2. CSS (Estilização do Site)
O CSS controla o design: cores, fontes e layout. Principais estilos:

Cores e Fontes Globais:

css
Copiar código
body {
    font-family: Avenir, sans-serif;
    color: #fff;
    background-color: #000;
}
Layout:

Navegação: Links alinhados horizontalmente.
Galeria: Trabalhos exibidos com imagens centralizadas em cartões.
Botões e Formulários:

css
Copiar código
form button {
    background-color: #4fc3f7;
    color: #000;
}
3. Estrutura de Arquivos
index.html: Estrutura principal do site.
styles.css: Estilos aplicados ao HTML.