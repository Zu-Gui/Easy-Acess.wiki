```markdown
# 👥 Canal de Utilidade Pública: Integração com Serviços Sociais

Esta página documenta o desenvolvimento técnico da interface de agregação de canais de cidadania e o componente para agendamento de atendimentos em órgãos governamentais.

---

## 🏛️ 1. Mapeamento de Portais Governamentais (`TelaServicoSocial.html`)

### 📝 Visão Geral
Painel unificado que oferece conexões diretas para os sistemas federais e municipais essenciais: **SUS**, **Meu INSS** e **CadÚnico**.

### 🎯 Requisitos Atendidos
* **RF.02 (Módulo Social):** Redirecionamento simplificado e centralizado de serviços assistenciais públicos.

### 🛠️ Destaques de Engenharia Visual
* **Ampliação de Área Clicável:** Os containers dos cards contam com gatilhos `onclick` nativos. Esta técnica elimina a necessidade de links textuais pequenos, facilitando a interação de usuários com baixa precisão motora.

### 💻 Código Semântico Base
```html
<div class="cards-servicos">
  <div class="card-servico" onclick="window.open('[https://www.gov.br/saude/pt-br](https://www.gov.br/saude/pt-br)', '_blank')">
    <img src="logosussocial.png" alt="SUS">
    <h3>SUS</h3>
    <p>Informações, consultas e serviços de saúde</p>
  </div>
  <div class="card-servico" onclick="window.open('[https://cadunico.dataprev.gov.br/#/](https://cadunico.dataprev.gov.br/#/)', '_blank')">
    <img src="CADUNICO.png" alt="CadÚnico">
    <h3>CadÚnico</h3>
    <p>Consulte e atualize seus dados</p>
  </div>
</div>
📅 2. Janela de Agendamentos Públicos (#modalAgendamento)
📝 Visão Geral
Componente de sobreposição em tela que disponibiliza um formulário minimalista para a seleção de datas e órgãos públicos.

🛠️ Destaques de Engenharia Visual
Controles Semânticos Limpos: Utilização de elementos estruturais nativos como tags <select> e inputs do tipo <input type="date"> para garantir a compatibilidade com leitores de ecrã assistivos de sistemas móveis e desktop.

💻 Código Semântico Base
HTML
<div class="modal" id="modalAgendamento">
  <div class="modal-conteudo">
    <h2>Agendar Atendimento</h2>
    <p>Qual serviço social você deseja?</p>
    <select id="servicoSocial">
      <option>SUS</option>
      <option>INSS</option>
      <option>CadÚnico</option>
    </select>
    <br><br>
    <p>Escolha uma data:</p>
    <input type="date" id="dataAgendamento">
    <br><br>
    <button onclick="confirmarAgendamento()">Confirmar</button>
    <button type="button" onclick="fecharModalAgendamento()">Fechar</button>
  </div>
</div>