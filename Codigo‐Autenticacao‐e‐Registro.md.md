# 🔑 Telas de Entrada: Landing Page, Cadastro e Login

Esta página documenta a estrutura técnica das interfaces públicas do sistema, responsáveis pela recepção, registro e autenticação segura do usuário.

---

## 🌐 1. Landing Page (`index.html`)
O ponto de entrada do sistema. Apresenta uma interface de apresentação institucional segmentada por âncoras (`#inicio`, `#como-funciona`, `#sobre`).

### 📌 Destaques do Código:
* **Navegação Dinâmica (Scroll Spy):** O script embutido monitora o evento de rolagem da janela e compara com o topo de cada seção, adicionando ou removendo dinamicamente a classe `.active` no menu superior para dar feedback visual claro de onde o usuário se encontra.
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

📝 2. Tela de Cadastro (cadastro.html)
Formulário projetado para mitigar erros cognitivos no momento do registro. Coleta apenas os dados estritamente necessários para a conformidade com as regras de negócio e a LGPD.

📌 Destaques do Código:
Entradas Simplificadas: Uso de campos nativos com placeholders instrucionais (placeholder="000.000.000-00" para o CPF).

Ação Direta: O botão de submissão executa a função global irParaTela(), que redireciona o usuário imediatamente para a área restrita do sistema (TelaFuncional.html) eliminando burocracias de carregamento.

💻 Estrutura Geral do Código:
HTML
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
🔓 3. Tela de Login (login.html)
Interface dividida em dois painéis (painel esquerdo ilustrativo / painel direito operacional) para uma autenticação limpa e focada.

📌 Destaques do Código:
Identificação Flexível: O campo de login é unificado para aceitar tanto e-mail quanto CPF, facilitando o acesso para idosos que possuem dificuldades em memorizar múltiplos endereços eletrônicos.

Ícones de Feedback: Uso de imagens de suporte dentro dos wrappers de entrada para identificação visual imediata do tipo de dado solicitado.

💻 Estrutura Geral do Código:
HTML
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