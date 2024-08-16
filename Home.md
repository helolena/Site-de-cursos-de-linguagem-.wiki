<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>World of Languages</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>World of Languages</h1>
        <p> Já pensou em aprender  3 idiomas por apenas R$ 199,90?
 Com professores fluentes e de alto nível.</p>
    </header>
    <main>
        <section id="idiomas">
            <h2>Nossos Idiomas</h2>
            <ul>
                <li><a href="idioma.html?lang=ingles">Inglês</a> </li> <p> Aqui você irá aprender na prática como aprender falar fluentemente <p/>
                <li><a href="idioma.html?lang=espanhol">Espanhol</a></li> <p> Aqui você irá aprender na prática como aprender falar fluentemente <p/>
                <li><a href="idioma.html?lang=frances">Francês</a></li><p> Aqui você irá aprender na prática como aprender falar fluentemente <p/>
                <li><a href="idioma.html?lang=alemao">Alemão</a></li><p> Aqui você irá aprender na prática como aprender falar fluentemente <p/>
                <li><a href="idioma.html?lang=italiano">Italiano</a></li><p> Aqui você irá aprender na prática como aprender falar fluentemente <p/>
                <li><a href="idioma.html?lang=portugues">Português</a></li><p> Aqui você irá aprender na prática como aprender falar fluentemente <p/>
                <li><a href="idioma.html?lang=russo">Russo</a></li><p> Aqui você irá aprender na prática como aprender falar fluentemente <p/>
                <li><a href="idioma.html?lang=chines">Chinês</a></li><p> Aqui você irá aprender na prática como aprender falar fluentemente <p/>
                <li><a href="idioma.html?lang=japones">Japonês</a></li><p> Aqui você irá aprender na prática como aprender falar fluentemente <p/>
                <li><a href="idioma.html?lang=arabe">Árabe</a></li><p> Aqui você irá aprender na prática como aprender falar fluentemente <p/>
                <li><a href="idioma.html?lang=coreano">Coreano</a></li><p> Aqui você irá aprender na prática como aprender falar fluentemente <p/>
                <li><a href="idioma.html?lang=hebraico">Hebraico</a></li><p> Aqui você irá aprender na prática como aprender falar fluentemente <p/>
                <li><a href="idioma.html?lang=turco">Turco</a></li><p> Aqui você irá aprender na prática como aprender falar fluentemente <p/>
                <li><a href="idioma.html?lang=hindu">Hindi</a></li><p> Aqui você irá aprender na prática como aprender falar fluentemente <p/>
                <li><a href="idioma.html?lang=grego">Grego</a></li><p> Aqui você irá aprender na prática como aprender falar fluentemente <p/>
                <li><a href="idioma.html?lang=latim">Latim</a></li><p> Aqui você irá aprender na prática como aprender falar fluentemente <p/>
                <li><a href="idioma.html?lang=polones">Polonês</a></li><p> Aqui você irá aprender na prática como aprender falar fluentemente <p/>
                <li><a href="idioma.html?lang=dinamarques">Dinamarquês</a></li><p> Aqui você irá aprender na prática como aprender falar fluentemente <p/>
                <li><a href="idioma.html?lang=holandes">Holandês</a></li><p> Aqui você irá aprender na prática como aprender falar fluentemente <p/>
                <li><a href="idioma.html?lang=swahili">Swahili</a></li><p> Aqui você irá aprender na prática como aprender falar fluentemente <p/>
            </ul>
        </section>

        <section id="plano">
            <h2>Plano Especial</h2>
            <p>Escolha 3 idiomas por apenas R$ 199,90 e comece sua jornada linguística hoje! Com a ajuda da World of Languages, viaje o mundo e aumente suas oportunidades. </p>
            <button onclick="window.location.href='plan.html'">Adquirir Plano</button>
        </section>
    </main>
    <footer>
        <p>© 2024 World of Languages</p>
    </footer>
</body>
</html>



/* Estilos gerais */
body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f4;
    color: #333;
    margin: 0;
    padding: 0;
}

header {
    background-color: #2c3e50;
    color: white;
    padding: 20px;
    text-align: center;
}

h1 {
    margin: 0;
    font-size: 2em;
}

p {
    font-size: 1.2em;
}

main {
    padding: 20px;
}

ul {
    list-style-type: none;
    padding: 0;
    margin: 0;
}

li {
    margin: 10px 0;
}

a {
    text-decoration: none;
    color: #2980b9;
    font-size: 1.1em;
}

a:hover {
    text-decoration: underline;
}

button {
    background-color: #2980b9;
    color: white;
    border: none;
    padding: 15px 30px;
    cursor: pointer;
    font-size: 1em;
}

button:hover {
    background-color: #3498db;
}

footer {
    background-color: #2c3e50;
    color: white;
    text-align: center;
    padding: 20px;
}

/* Estilos específicos para tablets (largura entre 768px e 1024px) */
@media (min-width: 768px) and (max-width: 1024px) {
    header {
        padding: 15px;
    }

    h1 {
        font-size: 2.5em;
    }

    p {
        font-size: 1.3em;
    }

    main {
        padding: 25px;
    }

    #idiomas, #plano {
        width: 100%;
        margin-bottom: 20px;
    }

    ul {
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        gap: 20px;
    }

    li {
        margin: 0;
        text-align: center;
    }

    a {
        font-size: 1.2em;
    }

    button {
        padding: 10px 20px;
        font-size: 1.1em;
    }

    footer {
        padding: 15px;
    }
}
