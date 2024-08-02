Welcome to the Site-de-cursos-de-linguagem- wiki!
Aqui está um exemplo simples de um site de cursos de linguagem, utilizando HTML e CSS. O design é responsivo para tablets, então você pode visualizar melhor em uma tela menor.

### Código HTML (index.html)

```html
<!DOC```
TYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="styles.css">
    <title>Curso de Linguagens</title>
</head>
<body>
    <header>
        <h1>Aprenda uma Nova Linguagem</h1>
        <nav>
            <ul>
                <li><a href="#cursos">Cursos</a></li>
                <li><a href="#sobre">Sobre Nós</a></li>
                <li><a href="#contato">Contato</a></li>
            </ul>
        </nav>
    </header>

    <section id="cursos">
        <h2>Nossos Cursos</h2>
        <div class="curso">
            <h3>Curso de Python</h3>
            <p>Aprenda a programar com Python, uma das linguagens mais populares do mundo.</p>
        </div>
        <div class="curso">
            <h3>Curso de JavaScript</h3>
            <p>Domine JavaScript e crie aplicações web dinâmicas.</p>
        </div>
        <div class="curso">
            <h3>Curso de HTML e CSS</h3>
            <p>Descubra como criar páginas web com HTML e CSS.</p>
        </div>
    </section>

    <section id="sobre">
        <h2>Sobre Nós</h2>
        <p>Somos uma plataforma dedicada ao ensino de linguagens de programação, com cursos online e interativos.</p>
    </section>

    <section id="contato">
        <h2>Contato</h2>
        <p>Email: contato@cursosdelinguagem.com</p>
    </section>

    <footer>
        <p>&copy; 2023 Cursos de Linguagem. Todos os direitos reservados.</p>
    </footer>
</body>
</html>
```

### Código CSS (styles.css)

```css
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background-color: #f4f4f4;
}

header {
    background: #35424a;
    color: #ffffff;
    padding: 20px 0;
    text-align: center;
}

nav ul {
    list-style: none;
    padding: 0;
}

nav ul li {
    display: inline;
    margin: 0 15px;
}

nav ul li a {
    color: #ffffff;
    text-decoration: none;
}

section {
    padding: 20px;
    margin: 20px;
    background: #ffffff;
    border-radius: 5px;
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
}

.curso {
    margin-bottom: 20px;
}

footer {
    text-align: center;
    padding: 20px 0;
    background: #35424a;
    color: #ffffff;
    position: relative;
    bottom: 0;
    width: 100%;
}
```

### Como Usar
1. Crie um arquivo chamado `index.html` e cole o código HTML acima.
2. Crie um arquivo chamado `styles.css` e cole o código CSS acima.
3. Abra o `index.html` em um navegador para visualizar o site.

Esse exemplo fornece uma estrutura básica para um site de cursos de linguagem, com um layout simples e uma navegação fácil. Você pode expandir e personalizar conforme necessário!