# ⚙️ Inteligência do Sistema: Comportamento Dinâmico e Manipulação do DOM

Esta página documenta a lógica de controle contida no arquivo `script.js`, detalhando como as funções em JavaScript gerenciam o estado global da interface, filtram informações e manipulam elementos em tempo real.

---

## 📊 1. Controle de Estado Global e Escopo

### 📝 Visão Geral
Gerenciamento centralizado das variáveis que moldam a acessibilidade física do sistema e as transições nativas de páginas.

### 🎯 Requisitos Atendidos
* **RF.04 (Acessibilidade Ativa):** Ajuste imediato do tamanho de textos e alternância de temas cromáticos.
* **Navegação Fluida:** Redirecionamento simplificado sem dependências de frameworks robustos.

### 🛠️ Destaques de Engenharia Técnica
* **Manipulação Direta de Propriedades inline:** Injeção direta de novos valores de escala (`px`) sobre o elemento raiz `document.body.style`.

### 💻 Arquitetura do Código
```javascript
let tamanhoFonte = 16;

function aumentarFonte(){
    tamanhoFonte += 1;
    document.body.style.fontSize = tamanhoFonte + 'px';
}

function diminuirFonte(){
    tamanhoFonte -= 1;
    document.body.style.fontSize = tamanhoFonte + 'px';
}

function modoEscuro(){
    document.body.classList.toggle('dark');
}

function abrirPagina(pagina){
    window.location.href = pagina;
}
🔎 2. Motor de Busca e Filtragem Assíncrona
📝 Visão Geral
Mecanismo de escuta ativa que intercepta a digitação do usuário e esconde registros não correspondentes para diminuir o esforço visual de idosos.

🎯 Requisitos Atendidos
Redução de Carga Cognitiva: Localização rápida de bancos, senhas e tutoriais sem necessidade de paginação ou recarregamento de tela.

🛠️ Destaques de Engenharia Técnica
Manipulação de Captura por Input: Uso do listener input associado ao método de padronização de strings toLowerCase(), varrendo arrays de nós do DOM via querySelectorAll.

💻 Arquitetura do Código
JavaScript
document.addEventListener("DOMContentLoaded", function(){
    const buscar = document.getElementById("buscar");
    if(buscar){
        buscar.addEventListener("input", function(){
            const texto = buscar.value.toLowerCase();
            const cards = document.querySelectorAll(".card-senha");

            cards.forEach(function(card){
                const conteudo = card.textContent.toLowerCase();
                if(conteudo.includes(texto)){
                    card.style.display = "flex";
                </div>else{
                    card.style.display = "none";
                }
            });
        });
    }
});
🛠️ 3. Criação e Exclusão Dinâmica de Componentes
📝 Visão Geral
Lógica que permite ao utilizador inserir novas credenciais na carteira digital de senhas ou criar novos lembretes em tempo real.

🎯 Requisitos Atendidos
RF.03 (Armazenamento Local): Inserção de nós na árvore estrutural HTML e remoção reativa de blocos indesejados.

🛠️ Destaques de Engenharia Técnica
Gerenciamento de Nós do DOM: Uso dos métodos de sistema document.createElement(), appendChild() para injeção e card.remove() para destruição de nós ancestrais.

💻 Arquitetura do Código
JavaScript
function adicionarSenha(){
    const nome = document.getElementById("nomeServico");
    const email = document.getElementById("emailServico");
    const senha = document.getElementById("senhaServico");

    if(nome.value === "" || email.value === "" || senha.value === ""){
        alert("Preencha todos os campos!");
        return;
    }

    const lista = document.querySelector(".lista-senhas");
    const novoCard = document.createElement("div");
    novoCard.classList.add("card-senha");

    novoCard.innerHTML = `
        <div class="dados-esquerda">
            <div><h3>${nome.value}</h3><p>${email.value}</p></div>
        </div>
        <div class="senha" data-senha="${senha.value}">*****</div>
        <div class="acoes">
            <i class="fa-regular fa-eye" onclick="mostrarSenha(this)"></i>
            <i class="fa-solid fa-pen"></i>
            <i class="fa-regular fa-trash-can" onclick="excluirSenha(this)"></i>
        </div>
    `;

    lista.appendChild(novoCard);
    document.getElementById("modal").style.display = "none";
    nome.value = ""; email.value = ""; senha.value = "";
}

function excluirSenha(icone){
    const card = icone.parentElement.parentElement;
    card.remove();
}
👁️ 4. Reveal Visual com Máscara de Proteção
📝 Visão Geral
Mecanismo de alternância que exibe a credencial em formato de texto limpo ou sob proteção por caracteres ocultos.

🎯 Requisitos Atendidos
Segurança e Privacidade (LGPD): Proteção visual contra captura de tela ou observação de terceiros no ambiente físico do idoso.

🛠️ Destaques de Engenharia Técnica
Leitura de Atributos Customizados: Captura de strings por getAttribute('data-senha') e manipulação direta de classes de ícones do FontAwesome (fa-eye / fa-eye-slash).

💻 Arquitetura do Código
JavaScript
function mostrarSenha(icone){
    const card = icone.parentElement.parentElement;
    const senhaDiv = card.querySelector(".senha");
    const senhaReal = senhaDiv.getAttribute("data-senha");

    if(senhaDiv.textContent.trim() === "*****"){
        senhaDiv.textContent = senhaReal;
        icone.classList.remove("fa-eye");
        icone.classList.add("fa-eye-slash");
    }else{
        senhaDiv.textContent = "*****";
        icone.classList.remove("fa-eye-slash");
        icone.classList.add("fa-eye");
    }
}