// =========================================
// 1. ALTERNAR MODO CLARO / ESCURO
// =========================================
const btnTema = document.getElementById("btn-tema");

if (btnTema) {
    btnTema.addEventListener("click", function () {
        document.body.classList.toggle("dark-mode");

        if (document.body.classList.contains("dark-mode")) {
            btnTema.textContent = "☀️ Modo Claro";
        } else {
            btnTema.textContent = "🌙 Modo Escuro";
        }
    });
}

// =========================================
// 2. SISTEMA DE CURTIDAS (ATÉ O LIMITE DE 10)
// =========================================
const LIMITE_LIKES = 10;
const botoes = document.querySelectorAll(".btn-like");

botoes.forEach(function (botao) {
    botao.addEventListener("click", function () {
        const artigo = botao.closest(".conteudo");
        const mensagemStatus = artigo.querySelector(".mensagem-status");
        const contadorSpan = botao.querySelector("span");
        let quantidadeAtual = Number(contadorSpan.textContent);

        if (quantidadeAtual < LIMITE_LIKES) {
            quantidadeAtual++;
            contadorSpan.textContent = quantidadeAtual;
            botao.classList.add("curtido");

            mensagemStatus.textContent = "Você curtiu o post!";
            mensagemStatus.className = "mensagem-status sucesso";
        }

        if (quantidadeAtual >= LIMITE_LIKES) {
            botao.disabled = true;
            const msgLimite = artigo.querySelector(".mensagem-limite");
            if (msgLimite) {
                msgLimite.style.display = "block";
            }
        }
    });
});