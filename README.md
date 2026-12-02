
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Color Acessível</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>
    <header>
        <h1>🎨 Color Acessível</h1>
        <p>Escolha cores e confira se elas oferecem boa leitura.</p>
    </header>

    <main>
        <section class="painel">
            <h2>Personalize suas cores</h2>

            <label for="fundo">Cor de fundo:</label>
            <input type="color" id="fundo" value="#FFFFFF">

            <label for="texto">Cor do texto:</label>
            <input type="color" id="texto" value="#202020">

            <div class="preview" id="preview">
                <h2>Exemplo de acessibilidade</h2>
                <p>Uma boa combinação de cores facilita a leitura e melhora a experiência de todos.</p>
                <button>Botão de exemplo</button>
            </div>

            <h3>Resultado do contraste</h3>
            <p id="resultado" aria-live="polite"></p>
            <p id="proporcao"></p>

            <button id="resetar">Restaurar cores</button>
        </section>

        <section class="informacoes">
            <h2>O que é acessibilidade de cores?</h2>
            <p>
                É a utilização de cores que permitem que diferentes pessoas
                consigam visualizar e compreender o conteúdo de uma página.
            </p>

            <h3>Dicas importantes:</h3>
            <ul>
                <li>Utilize bom contraste entre texto e fundo.</li>
                <li>Evite textos muito pequenos.</li>
                <li>Não utilize apenas cores para transmitir informações.</li>
                <li>Prefira combinações que facilitem a leitura.</li>
            </ul>
        </section>
    </main>

    <footer>
        <p>Projeto de acessibilidade digital | 2026</p>
    </footer>

    <script>
        const fundo = document.getElementById("fundo");
        const texto = document.getElementById("texto");
        const preview = document.getElementById("preview");
        const resultado = document.getElementById("resultado");
        const proporcao = document.getElementById("proporcao");

        function luminancia(hex) {
            const rgb = hex.match(/[A-Fa-f0-9]{2}/g)
                .map(v => parseInt(v, 16) / 255)
                .map(v => v <= 0.04045
                    ? v / 12.92
                    : Math.pow((v + 0.055) / 1.055, 2.4));

            return 0.2126 * rgb[0] +
                   0.7152 * rgb[1] +
                   0.0722 * rgb[2];
        }

        function atualizar() {
            preview.style.backgroundColor = fundo.value;
            preview.style.color = texto.value;

            const l1 = luminancia(fundo.value);
            const l2 = luminancia(texto.value);

            const maior = Math.max(l1, l2);
            const menor = Math.min(l1, l2);

            const contraste = (maior + 0.05) / (menor + 0.05);

            proporcao.textContent =
                "Taxa de contraste: " + contraste.toFixed(2) + ":1";

            if (contraste >= 7) {
                resultado.textContent = "Excelente! Atende ao nível AAA.";
            } else if (contraste >= 4.5) {
                resultado.textContent = "Muito bom! Atende ao nível AA.";
            } else if (contraste >= 3) {
                resultado.textContent =
                    "Contraste adequado apenas para textos grandes (AA).";
            } else {
                resultado.textContent =
                    "Contraste insuficiente. Escolha outras cores.";
            }
        }

        fundo.addEventListener("input", atualizar);
        texto.addEventListener("input", atualizar);

        document.getElementById("resetar").addEventListener("click", () => {
            fundo.value = "#FFFFFF";
            texto.value = "#202020";
            atualizar();
        });

        atualizar();
    </script>
</body>
</html>
