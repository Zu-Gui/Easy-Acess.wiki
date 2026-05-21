```markdown
# 📂 Módulos de Execução: Agregação Bancária, Cofre de Senhas e Suporte

Esta página documenta os módulos práticos voltados para a independência do usuário na gestão de suas contas, proteção visual de chaves de acesso e comunicação com a central de suporte.

---

## 🏦 1. Carteira de Serviços Bancários (`TelaServico.html`)

### 📝 Visão Geral
Agrega os cartões operacionais de canais financeiros e disponibiliza ferramentas para inserção dinâmica de novas instituições.

### 🎯 Requisitos Atendidos
* **Encaminhamento Direto:** Links isolados para portais oficiais como Caixa Econômica, INSS e Sicoob.
* **RF.02 (Inserção de Serviços):** Sistema de pop-up dinâmico (`#popupBancos`) para seleção e expansão da carteira de bancos.

### 🛠️ Destaques de Engenharia Visual
* **Janelas Modais Ocultas:** O elemento `#popupBancos` permanece isolado do fluxo visual da tela através da propriedade CSS `display: none` até ser invocado pela rotina do sistema.

### 💻 Código Semântico Base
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
🔑 2. Cofre de Gerenciamento de Senhas (TelaGerenciamentoSenha.html)
📝 Visão Geral
Módulo que atua como uma carteira digital protegida para armazenamento e consulta de credenciais de plataformas de terceiros.

🎯 Requisitos Atendidos
RF.03 (Gestão de Senhas): Mecanismos para cadastrar, visualizar sob demanda, editar e excluir chaves de acesso.

🛠️ Destaques de Engenharia Visual
Mascaramento por Atributo HTML5 (data-senha): A senha real digitada não fica exposta no nó de texto da página. Ela é gravada no atributo customizado data-senha="..." enquanto a interface renderiza apenas strings estáticas em formato de máscara (*****).

💻 Código Semântico Base
HTML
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
🤝 3. Central de Ajuda Interativa (TelaSuporte.html)
📝 Visão Geral
Canal de suporte e esclarecimento de dúvidas comuns, desenhado para evitar caminhos complexos ou termos técnicos.

🛠️ Destaques de Engenharia Visual
Injeção de Parâmetros por Evento: As perguntas frequentes utilizam a chamada de função passando argumentos diretos do tipo String contendo o título e a resposta para o Modal (#popupAjuda), reduzindo linhas extras de código no arquivo JavaScript.

💻 Código Semântico Base
HTML
<div class="item-pergunta" onclick="abrirPopupPergunta(
  'Como salvar senhas?',
  'Acesse a área de gerenciamento de senhas e clique em adicionar nova senha. Preencha os dados solicitados e confirme o salvamento...'
)">
  <span>Como salvar senhas?</span>
  <i class="fa-solid fa-chevron-right"></i>
</div>