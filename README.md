# portfolio-guilherme-
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portfólio | Guilherme Lago</title>

    <!-- Arquivo CSS -->
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- MENU PRINCIPAL -->
    <header>
        <nav class="menu">

            <h1 class="logo">GL</h1>

            <ul>
                <li><a href="#sobre">Sobre Mim</a></li>
                <li><a href="#formacao">Formação</a></li>
                <li><a href="#portfolio">Portfólio</a></li>
                <li><a href="#contato">Contato</a></li>
            </ul>

            <!-- Botão do tema -->
            <button id="botaoTema">🌙</button>

        </nav>
    </header>

    <!-- INÍCIO -->
    <section class="inicio">

        <div class="textoInicio">
            <p class="ola">OLÁ, EU SOU</p>

            <h2>
                GUILHERME <br>
                <span>LAGO</span>
            </h2>

            <h3>Estudante de Engenharia de Software</h3>

            <p>
                Apaixonado por tecnologia, programação e desenvolvimento web.
                Buscando aprender cada vez mais e transformar ideias em soluções.
            </p>

            <a href="#sobre" class="botao">Sobre Mim</a>
        </div>

    </section>

    <!-- SOBRE -->
    <section id="sobre" class="secao">

        <h2>Sobre Mim</h2>

        <p>
            Meu nome é Guilherme Lago, moro em Quatro Barras - PR e atualmente curso
            Engenharia de Software.
        </p>

        <p>
            Gosto bastante de tecnologia e estou sempre aprendendo coisas novas na área
            de programação e desenvolvimento web.
        </p>

        <p>
            Nos momentos livres gosto de ler livros, jogar sinuca e acompanhar futebol,
            principalmente em clima de Copa do Mundo.
        </p>

    </section>

    <!-- FORMAÇÃO -->
    <section id="formacao" class="secao">

        <h2>Formação</h2>

        <div class="card">

            <h3>Engenharia de Software</h3>

            <p>
                Curso superior em andamento.
            </p>

            <p>
                Cidade: Quatro Barras - PR
            </p>

            <p>
                Idiomas:
            </p>

            <ul>
                <li>Português - Nativo</li>
                <li>Inglês - Básico</li>
            </ul>

        </div>

    </section>

    <!-- PORTFÓLIO -->
    <section id="portfolio" class="secao">

        <h2>Portfólio</h2>

        <div class="portfolioContainer">

            <div class="cardPortfolio">
                <h3>Projeto em Desenvolvimento</h3>
                <p>
                    Espaço reservado para futuros projetos pessoais e acadêmicos.
                </p>
            </div>

            <div class="cardPortfolio">
                <h3>Projeto em Desenvolvimento</h3>
                <p>
                    Novos trabalhos serão adicionados em breve.
                </p>
            </div>

        </div>

    </section>

    <!-- CONTATO -->
    <section id="contato" class="secao">

        <h2>Contato</h2>

        <!-- Formulário -->
        <form id="formulario">

            <input type="text" id="nome" placeholder="Seu nome">

            <input type="email" id="email" placeholder="Seu e-mail">

            <textarea id="mensagem" placeholder="Digite sua mensagem"></textarea>

            <button type="submit">Enviar Mensagem</button>

        </form>

        <!-- Mensagem exibida pelo JavaScript -->
        <p id="statusMensagem"></p>

    </section>

    <!-- RODAPÉ -->
    <footer>

        <p>
            © 2026 - Guilherme Lago | Engenharia de Software
        </p>

    </footer>

    <!-- JavaScript -->
    <script src="script.js"></script>

</body>
</html>
/* CONFIGURAÇÕES GERAIS */
*{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body{
    font-family: Arial, Helvetica, sans-serif;
    background: #f5f5f5;
    color: #222;
    transition: 0.3s;
}

/* MENU */
header{
    background: #005c2b;
    position: sticky;
    top: 0;
    z-index: 100;
}

.menu{
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px 8%;
}

.logo{
    color: #ffdf00;
    font-size: 32px;
}

.menu ul{
    display: flex;
    list-style: none;
    gap: 25px;
}

.menu a{
    text-decoration: none;
    color: white;
    font-weight: bold;
    transition: 0.3s;
}

.menu a:hover{
    color: #ffdf00;
}

/* BOTÃO TEMA */
#botaoTema{
    background: #ffdf00;
    border: none;
    padding: 10px;
    border-radius: 8px;
    cursor: pointer;
}

/* INÍCIO */
.inicio{
    min-height: 90vh;
    display: flex;
    align-items: center;
    padding: 50px 8%;
    background: linear-gradient(to right, #005c2b, #008037);
    color: white;
}

.ola{
    color: #ffdf00;
    font-weight: bold;
    margin-bottom: 10px;
}

.textoInicio h2{
    font-size: 70px;
    line-height: 75px;
}

.textoInicio span{
    color: #ffdf00;
}

.textoInicio h3{
    margin: 20px 0;
}

.textoInicio p{
    max-width: 500px;
    line-height: 28px;
}

/* BOTÃO */
.botao{
    display: inline-block;
    margin-top: 25px;
    background: #ffdf00;
    color: #005c2b;
    padding: 14px 28px;
    border-radius: 8px;
    text-decoration: none;
    font-weight: bold;
}

/* SEÇÕES */
.secao{
    padding: 80px 8%;
}

.secao h2{
    color: #005c2b;
    margin-bottom: 30px;
    font-size: 35px;
}

/* CARDS */
.card{
    background: white;
    padding: 30px;
    border-left: 6px solid #ffdf00;
    border-radius: 10px;
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

/* PORTFÓLIO */
.portfolioContainer{
    display: flex;
    gap: 20px;
    flex-wrap: wrap;
}

.cardPortfolio{
    background: white;
    width: 300px;
    padding: 25px;
    border-radius: 10px;
    border-top: 5px solid #005c2b;
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

/* FORMULÁRIO */
form{
    display: flex;
    flex-direction: column;
    gap: 15px;
    max-width: 500px;
}

input,
textarea{
    padding: 15px;
    border: 1px solid #ccc;
    border-radius: 8px;
}

textarea{
    height: 140px;
    resize: none;
}

form button{
    background: #005c2b;
    color: white;
    border: none;
    padding: 15px;
    border-radius: 8px;
    cursor: pointer;
    font-weight: bold;
}

form button:hover{
    background: #008037;
}

/* RODAPÉ */
footer{
    background: #005c2b;
    color: white;
    text-align: center;
    padding: 20px;
}

/* TEMA ESCURO */
.dark{
    background: #111;
    color: white;
}

.dark .secao h2{
    color: #ffdf00;
}

.dark .card,
.dark .cardPortfolio{
    background: #1d1d1d;
    color: white;
}

/* RESPONSIVO */
@media(max-width: 768px){

    .menu{
        flex-direction: column;
        gap: 15px;
    }

    .textoInicio h2{
        font-size: 45px;
        line-height: 50px;
    }

    .portfolioContainer{
        flex-direction: column;
    }

}
// FORMULÁRIO DE CONTATO

document.getElementById("formulario").addEventListener("submit", function(event){

    // impede o recarregamento da página
    event.preventDefault();

    // captura dos valores
    let nome = document.getElementById("nome").value;
    let email = document.getElementById("email").value;
    let mensagem = document.getElementById("mensagem").value;

    let status = document.getElementById("statusMensagem");

    // validação dos campos
    if(nome === "" || email === "" || mensagem === ""){

        status.innerHTML = "Preencha todos os campos.";
        status.style.color = "red";

        return;
    }

    // validação simples do email
    if(!email.includes("@") || !email.includes(".")){

        status.innerHTML = "Digite um e-mail válido.";
        status.style.color = "red";

        return;
    }

    // mensagem de sucesso
    status.innerHTML = "Mensagem enviada com sucesso!";
    status.style.color = "green";

    // limpa formulário
    document.getElementById("formulario").reset();

});


// BOTÃO DE TEMA

document.getElementById("botaoTema").addEventListener("click", function(){

    document.body.classList.toggle("dark");

});
