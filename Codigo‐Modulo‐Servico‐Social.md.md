Com certeza! Vamos continuar a estruturação da sua **GitHub Wiki** com as páginas restantes do front-end.

Estas próximas páginas documentam detalhadamente o módulo de **Serviços Sociais**, o módulo **Pedagógico (Tutoriais)** e a **Estratégia de Estilização Inclusiva (CSS)** do projeto **Easy Access**.

---

# 📑 Página 5: `Codigo-Modulo-Servico-Social.md`

```markdown
# 👥 Módulo Operacional: Serviços Sociais (`TelaServicoSocial.html`)

Esta página detalha a implementação técnica do módulo de Serviços Sociais, focado no direcionamento para portais governamentais e na marcação de agendamentos públicos.

---

## 🏛️ 1. Integração com Órgãos Públicos
A interface expõe cards de acesso rápido para serviços essenciais à cidadania: **SUS**, **INSS** e **CadÚnico**. 

### 📌 Destaques do Código:
* **Ação por Clique Nativo (`onclick`):** Em vez de links tradicionais (`<a>`), os próprios cards atuam como botões clicáveis globais, utilizando a instrução `window.open('URL', '_blank')`. Isso amplia consideravelmente a área de clique, beneficiando utilizadores com tremores motores ou dificuldades de precisão.

### 💻 Estrutura Geral dos Cards:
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

```

---

## 📅 2. Sistema de Agendamentos Públicos (`#modalAgendamento`)

Permite ao utilizador simular ou registar uma intenção de atendimento presencial em órgãos públicos através de uma janela sobreposta (modal).

### 📌 Destaques do Código:

* **Gatilhos de Controle:** O botão contido no card lateral dispara a função `abrirModalAgendamento()`, alterando a propriedade de exibição do elemento para `display: flex`. O encerramento e a confirmação são geridos respetivamente por `fecharModalAgendamento()` e `confirmarAgendamento()`.

### 💻 Estrutura Geral do Modal:

```html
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

```

```

---

# 📑 Página 6: `Codigo-Modulos-Pedagogicos-Tutoriais.md`

```markdown
# 📚 Módulo Pedagógico: Central de Aprendizagem e Tutoriais

Esta página documenta os ficheiros criados para capacitar o utilizador leigo no uso da internet e na navegação interna da plataforma.

---

## 📖 1. Listagem de Conteúdos (`TelaTutorial.html`)
Apresenta uma grelha organizada de guias práticos focados em finanças, privacidade e documentação digital.

### 📌 Destaques do Código:
* **Suporte a Mídias Diversas:** O sistema está preparado tanto para abrir guias em páginas internas de imagem quanto para direcionar para canais externos de vídeo assistido (como o YouTube), utilizando o atributo `target="_blank"`.

### 💻 Estrutura da Grelha de Tutoriais:
```html
<div class="grid-tutoriais">
  <div class="card-tutorial">
    <img src="capatutorial01.png" alt="Tutorial 1" onclick="window.open('TelaTutorialImage.html', '_blank')">
    <div class="info-tutorial">
      <h3>Tutorial 1</h3>
      <h4>Serviços Bancários</h4>
      <p>Como acessar e utilizar serviços bancários online.</p>
    </div>
  </div>

  <div class="card-tutorial">
    <a href="[https://www.youtube.com/watch?v=SEU_LINK](https://www.youtube.com/watch?v=SEU_LINK)" target="_blank">
      <img src="capatutorial02.png" alt="Tutorial 2">
    </a>
    <div class="info-tutorial">
      <h3>Tutorial 2</h3>
      <h4>Segurança e Privacidade</h4>
      <p>Aprenda a proteger seus dados e manter sua conta segura.</p>
    </div>
  </div>
</div>

```

---

## 🖼️ 2. Visualizador de Guias Visuais (`TelaTutorialImage.html`)

Uma interface minimalista construída especificamente para exibir infográficos passo a passo em ecrã inteiro.

### 📌 Destaques do Código:

* **Foco Total (Zero Distração):** Isola completamente o utilizador de menus, botões ou barras laterais, permitindo foco exclusivo na imagem instrucional carregada (`TelaLogoimage.jpeg`).

### 💻 Estrutura do Arquivo:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tutorial - Easy Access</title>
    <link rel="stylesheet" href="styletutorialimage.css">
</head>
<body>
    <div class="imagem-tela">
        <img src="TelaLogoimage.jpeg" alt="Infográfico explicativo do tutorial">
    </div>
</body>
</html>

```

```

---

# 📑 Página 7: `Arquitetura-CSS-e-Estilizacao-Inclusiva.md`

```markdown
# 🎨 Estratégia de Estilização: CSS e Design de Inclusão

Esta página documenta as regras de design aplicadas nas folhas de estilo para garantir conformidade com as diretrizes **WCAG 2.1** e **ISO 9241-11**.

---

## 👁️ 1. Mecanismo de Alto Contraste (`.dark`)
Para atingir a razão de contraste mínima de **7:1**, o sistema utiliza a inversão global de escopo CSS acionada pela classe `.dark` injetada no `body`.

### 💻 Implementação Base do Tema Escuro:
```css
/* Padrão de Cores Claro (Light Mode) */
:root {
    --bg-principal: #ffffff;
    --texto-principal: #333333;
    --roxo-acessivel: #6f42c1;
    --cinza-suporte: #f8f9fa;
}

/* Transição Automática por Classe Injetada via JavaScript */
body.dark {
    background-color: #121212 !important;
    color: #ffffff !important;
}

body.dark .card, 
body.dark .card-banco, 
body.dark .card-senha {
    background-color: #1e1e1e !important;
    border: 2px solid #ffffff !important; /* Borda reforçada para melhor definição visual */
    color: #ffffff !important;
}

body.dark input, 
body.dark select {
    background-color: #2d2d2d !important;
    color: #ffffff !important;
    border: 2px solid #6f42c1 !important;
}

```

---

## 📱 2. Dimensionamento e Alinhamento de Grelhas Inclusivas

Os componentes são organizados utilizando **CSS Grid** e **Flexbox** para evitar sobreposição de texto quando o tamanho da fonte for aumentado em até 200%.

### 📌 Regras de Layout Seguro:

* **Grelhas Flexíveis:** Uso de `grid-template-columns: repeat(auto-fit, minmax(300px, 1fr))` para que os cards se reposicionem verticalmente de forma automática em vez de espremer o texto escrito.
* **Componentes Switch (Sliders):** Estilização acessível dos botões liga/desliga de recursos na tela de configurações.

### 💻 CSS dos Componentes Switch:

```css
/* Container do botão de alternância */
.switch {
  position: relative;
  display: inline-block;
  width: 60px;
  height: 34px;
}

/* Esconde o checkbox nativo */
.switch input { 
  opacity: 0;
  width: 0;
  height: 0;
}

/* O controle deslizante físico */
.slider {
  position: absolute;
  cursor: pointer;
  top: 0; left: 0; right: 0; bottom: 0;
  background-color: #ccc;
  transition: .4s;
  border-radius: 34px;
}

input:checked + .slider {
  background-color: #6f42c1; /* Cor de destaque ativa */
}

```

```

---

Com a criação destas páginas, toda a arquitetura de arquivos carregados (`HTML`, `JS` e a lógica de design do `CSS`) fica perfeitamente documentada na sua **GitHub Wiki**. O projeto está completo e documentado de forma exemplar!

```