projeto-ong/
├─ index.html
├─ projetos.html
├─ cadastro.html
├─ css/
│   └─ styles.css
├─ js/
│   └─ scripts.js
└─ images/
    ├─ logo.png
    ├─ hero.jpg
    └─ placeholder.jpg
├─ README.md
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nome da ONG — Página Inicial</title>
    <link rel="stylesheet" href="css/styles.css">
</head>
<body>
    <header>
        <h1>Nome da ONG</h1>
        <nav>
            <ul>
                <li><a href="index.html">Início</a></li>
                <li><a href="projetos.html">Projetos</a></li>
                <li><a href="cadastro.html">Cadastro</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <section>
            <h2>Sobre a Organização</h2>
            <p>Essa ONG fictícia atua em projetos sociais para melhorar a comunidade.</p>
        </section>

        <section>
            <h2>Contato</h2>
            <p>E-mail: contato@exemplo.org</p>
            <p>Telefone: (00) 0000-0000</p>
        </section>

        <figure>
            <img src="images/hero.jpg" alt="Imagem da ONG ou projeto">
            <figcaption>Legenda da imagem.</figcaption>
        </figure>
    </main>

    <footer>
        <p>&copy; 2025 Nome da ONG — Todos os direitos reservados.</p>
    </footer>
</body>
</html>

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nome da ONG — Projetos</title>
    <link rel="stylesheet" href="css/styles.css">
</head>
<body>
    <header>
        <h1>Nome da ONG</h1>
        <nav>
            <ul>
                <li><a href="index.html">Início</a></li>
                <li><a href="projetos.html">Projetos</a></li>
                <li><a href="cadastro.html">Cadastro</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <h2>Projetos Sociais</h2>

        <section>
            <article>
                <h3>Projeto Educação</h3>
                <figure>
                    <img src="images/placeholder.jpg" alt="Crianças estudando">
                    <figcaption>Oficinas educativas semanais</figcaption>
                </figure>
                <p>Descrição: aulas de reforço, oficinas e atividades culturais.</p>
            </article>

            <article>
                <h3>Projeto Saúde</h3>
                <p>Atividades de promoção de saúde e bem-estar na comunidade.</p>
            </article>
        </section>

        <section>
            <h2>Voluntariado</h2>
            <p>Interessado em ajudar? Faça seu cadastro.</p>
            <p><a href="cadastro.html">Ir para cadastro</a></p>
        </section>
    </main>

    <footer>
        <p>&copy; 2025 Nome da ONG — Todos os direitos reservados.</p>
    </footer>
</body>
</html>
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nome da ONG — Cadastro</title>
    <link rel="stylesheet" href="css/styles.css">
    <script src="js/scripts.js" defer></script>
</head>
<body>
    <header>
        <h1>Nome da ONG</h1>
        <nav>
            <ul>
                <li><a href="index.html">Início</a></li>
                <li><a href="projetos.html">Projetos</a></li>
                <li><a href="cadastro.html">Cadastro</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <h2>Cadastro</h2>
        <form id="form-cadastro" action="#" method="post" novalidate>
            <fieldset>
                <legend>Dados pessoais</legend>
                <label for="nome">Nome completo*</label>
                <input id="nome" name="nome" type="text" required minlength="3">

                <label for="email">E-mail*</label>
                <input id="email" name="email" type="email" required>

                <label for="cpf">CPF*</label>
                <input id="cpf" name="cpf" type="text" placeholder="000.000.000-00" required pattern="\d{3}\.\d{3}\.\d{3}-\d{2}">

                <label for="telefone">Telefone</label>
                <input id="telefone" name="telefone" type="tel" placeholder="(00) 00000-0000">
            </fieldset>

            <fieldset>
                <legend>Endereço</legend>
                <label for="logradouro">Endereço</label>
                <input id="logradouro" name="logradouro" type="text">

                <label for="cep">CEP</label>
                <input id="cep" name="cep" type="text" placeholder="00000-000">

                <label for="cidade">Cidade</label>
                <input id="cidade" name="cidade" type="text">

                <label for="estado">Estado</label>
                <select id="estado" name="estado">
                    <option value="">Selecione</option>
                    <option value="SP">SP</option>
                    <option value="RJ">RJ</option>
                    <option value="MG">MG</option>
                </select>
            </fieldset>

            <button type="submit">Enviar cadastro</button>
            <p id="formMessage"></p>
        </form>
    </main>

    <footer>
        <p>&copy; 2025 Nome da ONG — Todos os direitos reservados.</p>
    </footer>
</body>
</html>

body { font-family: Arial, sans-serif; margin: 0; padding: 0; }
header, footer { background-color: #f5f5f5; padding: 1em; }
nav ul { list-style: none; padding: 0; display: flex; gap: 1em; }
nav a { text-decoration: none; color: #0073e6; }
main { padding: 1em; }
fieldset { margin-bottom: 1em; padding: 1em; }
input, select, button { width: 100%; padding: 0.5em; margin-top: 0.3em; }
button { background-color: #0073e6; color: #fff; border: none; cursor: pointer; }
button:hover { opacity: 0.9; }
figure { margin: 1em 0; }
figcaption { font-size: 0.9em; color: #555; }
document.addEventListener('DOMContentLoaded', function () {
    function onlyDigits(value) { return value.replace(/\D/g, ''); }

    var cpfInput = document.getElementById('cpf');
    if (cpfInput) {
        cpfInput.addEventListener('input', function () {
            var v = onlyDigits(this.value).slice(0,11);
            v = v.replace(/^(\d{3})(\d)/, '$1.$2');
            v = v.replace(/^(\d{3})\.(\d{3})(\d)/, '$1.$2.$3');
            v = v.replace(/\.(\d{3})(\d)/, '.$1-$2');
            this.value = v;
        });
    }

    var telInput = document.getElementById('telefone');
    if (telInput) {
        telInput.addEventListener('input', function () {
            var v = onlyDigits(this.value).slice(0,11);
            if (v.length > 10) {
                v = v.replace(/^(\d{2})(\d{5})(\d{4})/, '($1) $2-$3');
            } else {
                v = v.replace(/^(\d{2})(\d{4})(\d{0,4})/, '($1) $2-$3');
            }
            this.value = v;
        });
    }

    var form = document.getElementById('form-cadastro');
    if (form) {
        form.addEventListener('submit', function (e) {
            if (!form.checkValidity()) {
                e.preventDefault();
                form.reportValidity();
                document.getElementById('formMessage').textContent = 'Por favor, corrija os campos em destaque.';
                return;
            }
            e.preventDefault();
            document.getElementById('formMessage').textContent = 'Cadastro enviado com sucesso (simulado).';
            form.reset();
        });
    }
});
