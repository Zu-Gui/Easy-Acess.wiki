# 🔑 Portais de Entrada: Apresentação, Registro e Login

Esta página documenta a arquitetura técnica das interfaces públicas do sistema, responsáveis pela recepção de novos utilizadores, captação segura de dados e autenticação de perfil.

---

## 🌐 1. Portal Público de Apresentação (`index.html`)

### 📝 Visão Geral
Atua como a Landing Page institucional do produto. Apresenta uma interface de rolagem contínua dividida em seções estratégicas de valor social.

### 🎯 Requisitos Atendidos
* **Acolhimento Informativo:** Centralização de chamadas para ação (CTA) claras para direcionamento de utilizadores leigos.
* **Navegação Assistida:** Script nativo de rastreio de posição para feedback visual do menu superior.

### 🛠️ Destaques de Engenharia Visual
* **Scroll Spy System:** O script monitora o evento de rolagem (`window.scrollY`) comparando com o topo de cada âncora (`section.offsetTop - 150`), aplicando dinamicamente a classe `.active` no link correspondente.
* **Layout Responsivo:** Divisão limpa entre blocos de texto instrucionais e imagens de suporte em grelha flexível.

### 💻 Código Semântico Base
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
📝 2. Formulário de Cadastro Inclusivo (cadastro.html)
📝 Visão Geral
Interface desenvolvida sob critérios de usabilidade cognitiva para permitir a criação de contas sem barreiras ou formulários complexos.

🎯 Requisitos Atendidos
RF.01 (Cadastro de Perfil): Coleta simplificada de Nome Completo, Data de Nascimento, Sexo, E-mail, Telefone e CPF.

🛠️ Destaques de Engenharia Visual
Inputs de Baixo Esforço: Placeholders instrucionais que exemplificam o formato esperado do dado (ex: placeholder="000.000.000-00").

Roteamento Imediato: O evento onclick do botão de envio dispara a função irParaTela(), injetando a rota da área restrita diretamente na API de localização do navegador.

💻 Código Semântico Base
HTML
<div class="form-box">
  <h2>Cadastro</h2>
  <form>
    <div class="form-group">
      <label for="nome">Nome Completo</label>
      <input type="text" id="nome" name="nome" placeholder="Digite seu nome completo" required>
    </div>
    <div class="form-group">
      <label for="sexo">Sexo</label>
      <select id="sexo" name="sexo" required>
        <option value="">Selecione</option>
        <option value="feminino">Feminino</option>
        <option value="masculino">Masculino</option>
      </select>
    </div>
    <div class="form-group">
      <label for="cpf">CPF</label>
      <input type="text" id="cpf" name="cpf" placeholder="000.000.000-00" required>
    </div>
    <button type="button" class="btn-submit" onclick="irParaTela()">Cadastrar</button>
  </form>
</div>
🔓 3. Interface de Autenticação Unificada (login.html)
📝 Visão Geral
Página de login dividida em um painel lateral esquerdo com ilustrações de reforço contextual e um painel direito operacional contendo os campos de entrada.

🎯 Requisitos Atendidos
Flexibilidade de Acesso: Entrada agnóstica preparada para aceitar o e-mail cadastrado ou o número do CPF.

🛠️ Destaques de Engenharia Visual
Wrappers de Entrada (.input-wrapper): Elementos compostos que encapsulam ícones vetoriais de suporte gráfico (iconUsuarioUsuario.png) alinhados aos campos de texto para facilitar a identificação visual rápida do tipo de informação solicitada.

💻 Código Semântico Base
HTML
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