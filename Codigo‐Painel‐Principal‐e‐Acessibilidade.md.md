# 📱 Dashboard Central, Perfil Seguro e Painel de Customização

Esta página documenta a arquitetura de controle da área logada, o menu lateral de navegação fixa e a engenharia de componentes para ativação de acessibilidade visual e sonoro.

---

## 🏠 1. Painel Principal do Usuário (`TelaFuncional.html`)

### 📝 Visão Geral
Área de trabalho restrita projetada com blocos de atalho de grandes dimensões e uma seção integrada para o gerenciamento de alertas e lembretes cotidianos.

### 🎯 Requisitos Atendidos
* **RF.02 (Direcionamento Pessoal):** Cards amplos para salto imediato para os módulos de Serviços Bancários, Sociais e Gestão de Senhas.
* **Redução de Carga Cognitiva:** Mural de lembretes importantes com ícones temáticos (calendário, cápsulas e livros).

### 🛠️ Destaques de Engenharia Visual
* **Barra Lateral de Rota Fixa (`.menulateral`):** Menu de navegação persistente que utiliza a biblioteca FontAwesome vinculada a funções de redirecionamento imediato no clique.

### 💻 Código Semântico Base
```html
<section class="cards">
  <div class="card banco">
    <div class="icone azul"><i class="fa-solid fa-building-columns"></i></div>
    <h3>Serviços Bancários</h3>
    <p>Consulta de saldo, pagamentos e transferências.</p>
    <button onclick="abrirPagina('TelaServico.html')">ACESSAR →</button>
  </div>
  <div class="card senha">
    <div class="icone roxo"><i class="fa-solid fa-lock"></i></div>
    <h3>Gerenciar Senhas</h3>
    <p>Guarde suas senhas com segurança e facilidade.</p>
    <button onclick="abrirPagina('TelaGerenciamentoSenha.html')">ACESSAR →</button>
  </div>
</section>

⚙️ 2. Central de Controle de Acessibilidade (TelaConfiguracao.html)
📝 Visão Geral
Painel técnico que abriga os seletores físicos de controle de acessibilidade, permitindo que o utilizador ative ou desative modificações na interface.

🎯 Requisitos Atendidos
RNF.01 / RF.04 (Recursos de Inclusão): Chaves de controle para tamanho de fonte, alto contraste, leitura de ecrã e comandos de voz.

🛠️ Destaques de Engenharia Visual
Componentes Switch Slider: Checkboxes customizados que atuam como interruptores visuais acionando funções como toggleLeitura(this) e toggleFonte(this).

💻 Código Semântico Base

<div class="card-config">
  <h3>Recursos Visuais</h3>
  <div class="item-config">
    <span>Alterar tamanho da fonte</span>
    <label class="switch">
      <input type="checkbox" checked onchange="toggleFonte(this)">
      <span class="slider"></span>
    </label>
  </div>
  <div class="item-config">
    <span>Alto Contraste</span>
    <label class="switch">
      <input type="checkbox" checked onchange="toggleFonte(this)">            
      <span class="slider"></span>
    </label>
  </div>
</div>

👤 3. Gerenciamento de Dados do Perfil (TelaPerfil.html)
📝 Visão Geral
Interface desenvolvida para exibição clara das informações cadastrais do utilizador, mitigando alterações acidentais de dados.

🎯 Requisitos Atendidos
Segurança Operacional: Blindagem temporária de inputs contra digitação por usuários leigos.

🛠️ Destaques de Engenharia Visual
Inputs Blindados com Controle Remoto: Todos os campos de texto iniciam com o atributo de sistema disabled. O controle do estado lógico é feito através do botão #btnEditar manipulado via script.

💻 Código Semântico Base

HTML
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