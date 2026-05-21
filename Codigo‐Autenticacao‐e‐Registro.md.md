Aqui está a estruturação das páginas da Wiki focadas exclusivamente no **Código-Fonte do Front-End** do projeto **Easy Access**.

Estas páginas documentam a arquitetura de cada arquivo, explicando como os elementos do código implementam os requisitos práticos de acessibilidade e usabilidade para o usuário final.

---

# 📑 Página 1: `Codigo-Autenticacao-e-Registro.md`

```markdown
# 🔑 Telas de Entrada: Landing Page, Cadastro e Login

Esta página documenta a estrutura técnica das interfaces públicas do sistema, responsáveis pela recepção, registro e autenticação segura do usuário.

---

## 🌐 1. Landing Page (`index.html`)
O ponto de entrada do sistema. Apresenta uma interface de apresentação institucional segmentada por âncoras (`#inicio`, `#como-funciona`, `#sobre`).

### 📌 Destaques do Código:
* **Navegação Dinâmica (Scroll Spy):** O script embutido monitora o evento de rolagem da janela (`window.scrollY`) e compara com o topo de cada seção (`section.offsetTop`), adicionando ou removendo dinamicamente a classe `.active` no menu superior para dar feedback visual claro de onde o usuário se encontra.
* **Componentes de Acessibilidade:** Uso da fonte *Poppins* com pesos bem definidos e elementos estruturais sem poluição visual.

### 💻 Estrutura Geral do Código:
```html
<header class="header">
  <div class="container nav">
    <div class="logo">
      <img src="logoroxo.png" alt="Logo Easy Access roxo" class="logo-img">
      <span>EASY ACCESS</span>
    </div>
    <nav class="menu">
      <a href="#inicio" class="nav-link active">Início</a>
      <a href="#como-funciona" class="nav-link">Como Funciona</a>
      <a href="#sobre" class="nav-link">Sobre Nós</a>
    </nav>
    <a href="login.html" class="btn btn-login">Entrar</a>
  </div>
</header>

```

---

## 📝 2. Tela de Cadastro (`cadastro.html`)

Formulário projetado para mitigar erros cognitivos no momento do registro. Coleta apenas os dados estritamente necessários para a conformidade com as regras de negócio e a LGPD.

### 📌 Destaques do Código:

* **Entradas Simplificadas:** Uso de campos nativos com placeholders instrucionais (ex: `placeholder="000.000.000-00"` para o CPF).
* **Ação Direta:** O botão de submissão executa a função global `irParaTela()`, que redireciona o usuário imediatamente para a área restrita do sistema (`TelaFuncional.html`) eliminando burocracias de carregamento.

### 💻 Estrutura Geral do Código:

```html
<form>
  <div class="form-group">
    <label for="nome">Nome Completo</label>
    <input type="text" id="nome" name="nome" placeholder="Digite seu nome completo" required>
  </div>
  <div class="form-group">
    <label for="dataNascimento">Data de Nascimento</label>
    <input type="date" id="dataNascimento" name="dataNascimento" required>
  </div>
  <div class="form-group">
    <label for="email">E-mail</label>
    <input type="email" id="email" name="email" placeholder="Digite seu e-mail" required>
  </div>
  <div class="form-group">
    <label for="cpf">CPF</label>
    <input type="text" id="cpf" name="cpf" placeholder="000.000.000-00" required>
  </div>
  <button type="button" class="btn-submit" onclick="irParaTela()">Cadastrar</button>
</form>

```

---

## 🔓 3. Tela de Login (`login.html`)

Interface dividida em dois painéis (painel esquerdo ilustrativo / painel direito operacional) para uma autenticação limpa e focada.

### 📌 Destaques do Código:

* **Identificação Flexível:** O campo de login é unificado para aceitar tanto e-mail quanto CPF, facilitando o acesso para idosos que possuem dificuldades em memorizar múltiplos endereços eletrônicos.
* **Ícones de Feedback:** Uso de imagens de suporte dentro dos wrappers de entrada (`iconUsuarioUsuario.png`, `iconCadeadoSenha.png`) para identificação visual imediata do tipo de dado solicitado.

### 💻 Estrutura Geral do Código:

```html
<div class="form-box">
  <h2>Entrar</h2>
  <form>
    <div class="form-group">
      <label for="email">E-mail ou CPF</label>
      <div class="input-wrapper">
        <img src="iconUsuarioUsuario.png" alt="Usuário" class="input-icon">
        <input type="text" id="email" placeholder="Digite seu e-mail ou CPF"/>
      </div>
    </div>
    <div class="form-group">
      <label for="senha">Senha</label>
      <div class="input-wrapper">
        <img src="iconCadeadoSenha.png" alt="Senha" class="input-icon">
        <input type="password" id="senha" placeholder="Digite sua senha"/>
        <img src="iconOlhoSenha.png" alt="Mostrar senha" class="eye-icon-img">
      </div>
    </div>
    <button type="button" class="btn-login" onclick="entrar()">Entrar</button>
  </form>
</div>

```

```

---

# 📑 Página 2: `Codigo-Painel-Principal-e-Acessibilidade.md`

```markdown
# 📱 Painel de Controle, Perfil e Configuração de Acessibilidade

Esta página documenta a área logada do usuário, o menu de navegação lateral fixa e os controladores físicos de recursos visuais e auditivos.

---

## 🏠 1. Painel Principal Restrito (`TelaFuncional.html`)
Interface central que recepciona o usuário logado com mensagens de acolhimento personalizadas e blocos de ações rápidas.

### 📌 Destaques do Código:
* **Menu Lateral Fixo (`.menulateral`):** Menu estruturado com listas (`<ul>` / `<li>`) e ícones do FontAwesome. Permite a transição instantânea de páginas via `onclick="abrirPagina('...')"` passados ao `script.js`.
* **Mural de Lembretes Dinâmico:** Seção dedicada ao gerenciamento de avisos importantes da rotina do usuário (como contas de luz e ingestão de medicamentos). Possui um componente modal integrado (`#modalLembrete`) para a inserção de novos alertas.

### 💻 Estrutura Geral do Código:
```html
<section class="cards">
  <div class="card banco">
    <div class="icone azul"><i class="fa-solid fa-building-columns"></i></div>
    <h3>Serviços Bancários</h3>
    <button onclick="abrirPagina('TelaServico.html')">ACESSAR →</button>
  </div>
  <div class="card social">
    <div class="icone verde"><i class="fa-solid fa-users"></i></div>
    <h3>Serviços Sociais</h3>
    <button onclick="abrirPagina('TelaServicoSocial.html')">ACESSAR →</button>
  </div>
  <div class="card senha">
    <div class="icone roxo"><i class="fa-solid fa-lock"></i></div>
    <h3>Gerenciar Senhas</h3>
    <button onclick="abrirPagina('TelaGerenciamentoSenha.html')">ACESSAR →</button>
  </div>
</section>

```

---

## ⚙️ 2. Painel de Configurações (`TelaConfiguracao.html`)

Central técnica que hospeda os seletores de personalização de interface, permitindo que o usuário molde o sistema às suas limitações.

### 📌 Destaques do Código:

* **Componentes Switch Slider:** Uso de checkboxes estilizados como controles deslizantes para ativação e desativação em tempo real de recursos visuais (tamanho da fonte, alto contraste) e recursos sonoros (leitura de tela, comandos de voz).
* **Controle de Volume do Guia Sonoro:** Um seletor numérico (`#valorVolume`) controlado por cliques nos ícones de mais e menos que alteram o estado do script.

### 💻 Estrutura Geral do Código:

```html
<div class="card-config">
  <h3>Recursos Sonoros</h3>
  <div class="item-config">
    <span>Ativar leitura de tela</span>
    <label class="switch">
      <input type="checkbox" checked onchange="toggleLeitura(this)">
      <span class="slider"></span>
    </label>
  </div>
  <div class="item-config">
    <span class="titulo-item">Volume do guia sonoro</span>
    <div class="volume">
      <i class="fa-solid fa-plus" onclick="aumentarVolume()"></i>
      <span id="valorVolume">78</span>
      <i class="fa-solid fa-minus" onclick="diminuirVolume()"></i>
    </div>
  </div>
</div>

```

---

## 👤 3. Tela de Perfil do Usuário (`TelaPerfil.html`)

Espaço reservado para visualização e edição assistida dos dados cadastrais protegidos pela LGPD.

### 📌 Destaques do Código:

* **Estado de Inputs Controlado:** Por padrão, todos os campos de dados (`#nome`, `#email`, `#cpf`, etc.) iniciam com a propriedade HTML `disabled`, protegendo contra digitações acidentais. Ao clicar no botão de edição, a lógica do script inverte esse estado.

### 💻 Estrutura Geral do Código:

```html
<div class="campos-perfil">
    <input type="text" id="nome" value="Maria Silva" disabled>
    <input type="email" id="email" value="mariasilva@gmail.com" disabled>
    <input type="text" id="cpf" value="123.456.789-00" disabled>
</div>
<div class="botao-editar">
    <button id="btnEditar" onclick="editarPerfil()">
        <i class="fa-solid fa-pen"></i> EDITAR
    </button>
</div>

```

```

---

# 📑 Página 3: `Codigo-Modulos-Operacionais.md`

```markdown
# 📂 Módulos de Serviços, Gestão de Senhas e Ajuda

Esta página documenta a codificação dos módulos práticos do sistema, incluindo os redirecionamentos para serviços externos, pop-ups dinâmicos e a carteira de senhas.

---

## 🏦 1. Módulo de Serviços Bancários (`TelaServico.html`)
Exibe os bancos vinculados ao perfil do usuário e oferece mecanismos de direcionamento assistido e pop-ups.

### 📌 Destaques do Código:
* **Links Seguros Externos:** Os botões de acesso utilizam a propriedade de segurança `window.open('URL', '_blank')` para abrir os canais bancários oficiais em abas isoladas do navegador.
* **Injeção de Novos Elementos (`#popupBancos`):** Pop-up embutido em container flex oculto que é disparado ao clicar em "Adicionar", permitindo que o usuário inclua novos bancos à sua lista operacional.

### 💻 Estrutura Geral do Código:
```html
<div class="card-banco">
  <img src="logicaixa.jpeg" alt="Caixa" class="logo-banco">
  <div class="info-banco">
    <h3>Caixa Econômica Federal</h3>
    <p>Acesse sua conta, pagamentos, transferências e muito mais.</p>
    <div class="acoes">
      <button class="btn-acessar" onclick="window.open('[https://www.caixa.gov.br/](https://www.caixa.gov.br/)', '_blank')">ACESSAR</button>
      <button class="btn-senha">SALVAR SENHA</button>
    </div>
  </div>
</div>

```

---

## 🔑 2. Carteira de Gerenciamento de Senhas (`TelaGerenciamentoSenha.html`)

Implementação de um cofre visual de credenciais externas do usuário.

### 📌 Destaques do Código:

* **Armazenamento Seguro de Atributo (`data-senha`):** A senha real fica oculta da estrutura visível do texto, sendo injetada dentro de uma propriedade de dados customizada do HTML5 (`data-senha="VALOR"`). A tela renderiza apenas caracteres genéricos (`*****`), garantindo proteção visual contra curiosos.

### 💻 Estrutura Geral do Código:

```html
<div class="card-senha">
    <div class="dados-esquerda">
        <h3>INSS</h3>
        <p>maria.silva03@gmail.com</p>
    </div>
    <div class="senha" data-senha="12345">*****</div>
    <div class="acoes">
        <i class="fa-regular fa-eye" onclick="mostrarSenha(this)"></i>
        <i class="fa-solid fa-pen"></i>
        <i class="fa-regular fa-trash-can" onclick="excluirSenha(this)"></i>
    </div>
</div>

```

---

## 🤝 3. Central de Ajuda e FAQ (`TelaSuporte.html`)

Módulo voltado para acolhimento de dúvidas frequentes de usuários leigos através de gatilhos dinâmicos.

### 📌 Destaques do Código:

* **Gatilhos de Modais de Texto (`abrirPopupPergunta`):** Passagem de parâmetros do tipo *String* diretamente nos eventos `onclick` das divs de perguntas, alimentando dinamicamente o título e o corpo de texto do pop-up central sem a necessidade de recarregar a página.

### 💻 Estrutura Geral do Código:

```html
<div class="item-pergunta" onclick="abrirPopupPergunta(
  'Como acessar serviços?',
  'Para acessar os serviços disponíveis, utilize o menu lateral da plataforma. Escolha a categoria desejada e clique na opção correspondente...'
)">
  <span>Como acessar serviços?</span>
  <i class="fa-solid fa-chevron-right"></i>
</div>

```

```

---

# 📑 Página 4: `Codigo-Logica-Javascript.md`

```markdown
# ⚙️ Comportamento Geral do Sistema: Análise do `script.js`

Esta página documenta a inteligência de controle do front-end contida no arquivo `script.js`, detalhando o funcionamento interno de cada bloco de código.

---

## 📊 1. Controle Global de Variáveis e Transições de Escopo
O script gerencia o tamanho de fonte base e as transições de visualização simples.
* `aumentarFonte()` / `diminuirFonte()`: Incrementa ou decrementa a variável global numérica `tamanhoFonte` e aplica diretamente sobre o elemento `body` do documento.
* `abrirPagina(pagina)` / `irParaTela()` / `entrar()`: Funções puras que manipulam a API de localização do navegador (`window.location.href`) para mover o usuário entre as visões do sistema.

---

## 🔎 2. Motor de Filtragem e Busca em Tempo Real
Filtros aplicados para reduzir a carga cognitiva do usuário durante buscas em listas de serviços ou senhas.

```javascript
document.addEventListener("DOMContentLoaded", function(){
    const buscar = document.getElementById("buscar");
    if(buscar){
        buscar.addEventListener("input", function(){
            const texto = buscar.value.toLowerCase();
            const cards = document.querySelectorAll(".card-senha");

            cards.forEach(function(card){
                const conteudo = card.textContent.toLowerCase();
                if(conteudo.includes(texto)){
                    card.style.display = "flex"; // Mantém visível se houver correspondência
                }else{
                    card.style.display = "none"; // Oculta o elemento se não corresponder
                }
            });
        });
    }
});

```

---

## 🛠️ 3. Manipulação Dinâmica do DOM: Inserção e Remoção de Senhas

Gerencia a criação e exclusão dinâmica de nós (elementos HTML) na árvore da página de senhas sem necessidade de requisições de servidores.

```javascript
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

    // Injeta a estrutura HTML montando o nó com os dados informados
    novoCard.innerHTML = `
        <div class="dados-esquerda">
            <h3>${nome.value}</h3>
            <p>${email.value}</p>
        </div>
        <div class="senha" data-senha="${senha.value}">*****</div>
        <div class="acoes">
            <i class="fa-regular fa-eye" onclick="mostrarSenha(this)"></i>
            <i class="fa-solid fa-pen"></i>
            <i class="fa-regular fa-trash-can" onclick="excluirSenha(this)"></i>
        </div>
    `;

    lista.appendChild(novoCard); // Insere o elemento na interface
    document.getElementById("modal").style.display = "none"; // Fecha o modal
    
    // Limpa os inputs
    nome.value = ""; email.value = ""; senha.value = "";
}

function excluirSenha(icone){
    // Captura o elemento ancestral correto (o card completo) e remove da árvore
    const card = icone.parentElement.parentElement;
    card.remove();
}

```

---

## 👁️ 4. Máscara de Revelação Visual de Credenciais

Gerencia a troca de estados entre a segurança visual e a revelação de dados sensíveis na tela.

```javascript
function mostrarSenha(icone){
    const card = icone.parentElement.parentElement;
    const senhaDiv = card.querySelector(".senha");
    const senhaReal = senhaDiv.getAttribute("data-senha"); // Recupera o dado guardado

    if(senhaDiv.textContent.trim() === "*****"){
        senhaDiv.textContent = senhaReal; // Revela o dado real
        icone.classList.remove("fa-eye");
        icone.classList.add("fa-eye-slash"); // Altera o ícone de retorno do olho
    }else{
        senhaDiv.textContent = "*****"; // Reaplica a máscara de ocultação
        icone.classList.remove("fa-eye-slash");
        icone.classList.add("fa-eye");
    }
}

```

```

```