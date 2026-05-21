```markdown
# 🎨 Design de Inclusão: Folhas de Estilo e Padrões de Layout

Esta página documenta a arquitetura de estilização do sistema, focada na aplicação de temas de alto contraste, layouts flexíveis que previnem quebras com fontes grandes e estilização de controles táteis.

---

## 👁️ 1. Engenharia do Tema de Alto Contraste (`body.dark`)

### 📝 Visão Geral
Implementação da inversão cromática para fornecer uma visualização adaptada, atingindo a razão mínima de contraste de **7:1** exigida pelas normas de acessibilidade.

### 🎯 Requisitos Atendidos
* **RNF.01 (Acessibilidade Visual):** Tema de alta visibilidade acionado por um único clique pelo usuário leigo.

### 🛠️ Destaques de Engenharia Técnica
* **Injeção de Escopo por Classe:** Uso do seletor composto `.dark` associado à diretiva `!important` para sobrescrever as cores base de cartões, campos de texto e caixas de seleção.

### 💻 Arquitetura do Código
```css
/* Paleta de Cores Padrão (Modo Claro) */
:root {
    --bg-plataforma: #f4f6f9;
    --texto-escuro: #2b2b2b;
    --roxo-acessivel: #6f42c1;
    --borda-suave: #e2e8f0;
}

/* Estado Ativo do Modo de Alto Contraste */
body.dark {
    background-color: #121212 !important;
    color: #ffffff !important;
}

body.dark .card, 
body.dark .card-banco, 
body.dark .card-senha {
    background-color: #1e1e1e !important;
    border: 2px solid #ffffff !important; /* Borda branca reforçada para definição */
    color: #ffffff !important;
}

body.dark input, 
body.dark select {
    background-color: #2d2d2d !important;
    color: #ffffff !important;
    border: 2px solid #6f42c1 !important;
}
📱 2. Layout Inquebrável com CSS Grid e Flexbox
📝 Visão Geral
Estrutura de posicionamento elástica desenvolvida para que o layout se adapte de forma fluida quando o tamanho do texto for expandido.

🎯 Requisitos Atendidos
ISO 9241-11 (Eficácia Visual): Permite o aumento da fonte em até 200% sem causar quebras de linha, ocultação de componentes ou sobreposição de textos.

🛠️ Destaques de Engenharia Técnica
Grelhas Auto-Adaptáveis: Uso da propriedade grid-template-columns configurada com repeat(auto-fit, minmax(300px, 1fr)), fazendo com que os cards quebrem para novas linhas verticalmente de forma automática.

💻 Arquitetura do Código
CSS
/* Grid Inclusiva de Cards Operacionais */
.grid-tutoriais, 
.cards-servicos {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 24px;
    width: 100%;
}

/* Alinhamento Interno Flexível */
.card-banco, 
.card-senha {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 20px;
    border-radius: 12px;
    background-color: #ffffff;
    box-shadow: 0 4px 6px rgba(0,0,0,0.05);
}
🎛️ 3. Customização de Interruptores Táteis (Sliders)
📝 Visão Geral
Estilização das chaves de alternância da página de configurações, criando uma área de toque ampla e clara.

🛠️ Destaques de Engenharia Técnica
Ocultação Semântica de Inputs: Esconde o elemento nativo <input type="checkbox"> via opacidade zero, reconstruindo o componente gráfico interativo por meio da classe .slider.

💻 Arquitetura do Código
CSS
.switch {
  position: relative;
  display: inline-block;
  width: 60px;
  height: 34px;
}

.switch input { 
  opacity: 0; width: 0; height: 0;
}

.slider {
  position: absolute;
  cursor: pointer;
  top: 0; left: 0; right: 0; bottom: 0;
  background-color: #ccc;
  transition: .4s;
  border-radius: 34px;
}

input:checked + .slider {
  background-color: #6f42c1; /* Sinalizador roxo de ativação */
}