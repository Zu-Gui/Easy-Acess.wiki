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