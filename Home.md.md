🗂️ Índice Unificado da GitHub Wiki (Numeração Corrigida)
📋 Parte 1: Governança, Escopo e Planejamento
Página 1: Home.md (Visão Geral, Escopo da EAP e Linha de Base dos Marcos)

Página 2: Gestao-Cronograma-Custos.md (Estrutura de Equipe, Matriz RACI, Caminho Crítico e Orçamento)

Página 3: Qualidade-Seguranca-Acessibilidade.md (Diretrizes WCAG/LGPD, Métricas de Aceitação e Checklist de Homologação)

💻 Parte 2: Arquitetura de Código Front-End (HTML)
Página 4: Codigo-Autenticacao-e-Registro.md (Análise técnica de index.html, cadastro.html e login.html)

Página 5: Codigo-Painel-Principal-e-Acessibilidade.md (Análise técnica de TelaFuncional.html, TelaConfiguracao.html e TelaPerfil.html)

Página 6: Codigo-Modulos-Operacionais.md (Análise técnica de TelaServico.html, TelaGerenciamentoSenha.html e TelaSuporte.html)

Página 7: Codigo-Modulo-Servico-Social.md (Análise técnica de TelaServicoSocial.html e Modal de Agendamento)

Página 8: Codigo-Modulos-Pedagogicos-Tutoriais.md (Análise técnica de TelaTutorial.html e TelaTutorialImage.html)

⚙️ Parte 3: Inteligência, Estilização e Assets (JS / CSS / Mídia)
Página 9: Codigo-Logica-Javascript.md (Deep dive nas funções do arquivo script.js, filtros DOM e máscaras)

Página 10: Arquitetura-CSS-e-Estilizacao-Inclusiva.md (Regras de folha de estilo, inversão de alto contraste e Grids flexíveis)

Página 11: Codigo-Integracoes-e-Links-Externos.md (Mapeamento de endpoints e segurança de navegação preservada)

Página 12: Mapeamento-de-Assets-e-Imagens.md (Inventário completo e árvore de caminhos de mídias e logos)

🛠️ Arquivo de Sistema (Navegação Automática)
_Sidebar.md (Código de menu lateral que conecta todas as 12 páginas)

📋 Parte 1: Governança, Escopo e Planejamento
Página 1: Home.md
Markdown
# ♿ Projeto Easy Access - Documentação Oficial

Bem-vindo à Wiki oficial do **Easy Access**! Este espaço centraliza toda a documentação de engenharia de software, design inclusivo, governança de prazos, custos e padrões de qualidade do projeto.

## 🎯 Visão Geral do Projeto
O Easy Access nasceu com o propósito de implementar, de maneira fácil e intuitiva, um acesso descomplicado para pessoas leigas na área da tecnologia, assim como idosos e Pessoas com Deficiência (PCDs). A plataforma mitiga as barreiras digitais ao centralizar e simplificar o acesso a serviços essenciais.

---

## 🗂️ Estrutura Analítica do Projeto (EAP)
O escopo do projeto foi dividido nos seguintes pacotes de trabalho principais:

* **1.1 Gestão do Projeto:** Termo de abertura, gestão de riscos, monitoramento de qualidade, prazos e relatórios de encerramento.
* **1.2 Arquitetura e Design de Inclusão (UX/UI):** Prototipagem fiel (mobile/desktop), definição de cores intuitivas, fontes de fácil entendimento e fluxograma de navegação simples.
* **1.3 Módulo de Cadastro e Identificação Única (RF.01):** Interface de coleta de informações (CPF/Nome), gerador de código único e integração com banco de dados protegido.
* **1.4 Módulo para Acesso e Direcionamento Pessoal (RF.02):** Painel de seleção de categorias (bancário/social/senhas) e lógica de direcionamento intuitivo.
* **1.5 Módulo de Gestão de Senhas Simplificada (RF.03):** Interface para adicionar/visualizar credenciais, sistema de recuperação de senha com autenticação simples e criptografia LGPD.
* **1.6 Recursos de Acessibilidade Inclusiva (RF.04 / RNF.01):** Implementação de comandos de voz (entrada), leitor de tela (saída de áudio) e navegação assistida por atalhos de teclado.
* **1.7 Infraestrutura e Disponibilidade:** Configuração de servidores, hospedagem, testes de usabilidade com o público-alvo e lançamento oficial.

---

## 🏁 Linha de Base dos Marcos (Milestones)
O progresso do ciclo de vida do projeto é medido através de cinco marcos fundamentais:

1. **Marco 1:** Concepção do Projeto e Assinatura do Termo de Abertura.
2. **Marco 2:** Aprovação dos Protótipos de Alta Fidelidade (Mobile e Desktop).
3. **Marco 3:** Conclusão da Integração de Segurança e Banco de Dados (LGPD).
4. **Marco 4:** Validação dos Recursos de Acessibilidade (Leitor de tela e comandos de voz).
5. **Marco 5:** Lançamento Oficial do Easy Access nas plataformas (Web e Stores).
Página 2: Gestao-Cronograma-Custos.md
Markdown
# 📊 Governança do Projeto: Equipe, Prazos e Custos

Documentação sobre a estrutura organizacional, mapeamento de responsabilidades e as linhas de base de tempo e orçamento do projeto.

## 👥 Equipe e Atribuições Técnicas
O projeto possui um ciclo de vida de desenvolvimento total de **44 dias** conduzido pela seguinte estrutura de pessoal:

* **Ricardo Menezes (Gerente de Projeto):** Responsável por garantir o cumprimento do cronograma, controle orçamentário e emissão de reportes semanais de status.
* **Beatriz Rocha (Designer UI/UX):** Responsável pela parte visual da interface, paleta de alto contraste e fluxogramas simplificados.
* **Leonardo Farias (Dev. Backend Sênior):** Responsável pelo desenvolvimento do motor de identificação (gerador de código) e robustez do banco de dados.
* **Mariana Costa (Dev. Frontend & Analista de QA):** Responsável por converter os protótipos em código functional, integrar APIs de áudio e realizar testes de usabilidade eliminando bugs.
* **Henrique Silva (Esp. Segurança - Consultor):** Responsável pela arquitetura de proteção de dados e auditoria de criptografia segundo a LGPD (mobilizado a partir da 3ª semana).

---

## 🧮 Matriz de Responsabilidade (RACI)
Distribuição de responsabilidades sobre os pacotes críticos de trabalho:

| Atividade do Projeto | Beatriz | Leonardo | Mariana | Henrique | Ricardo |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **UX-01:** Paleta de Contraste | **R** | I | I | I | **A** |
| **UX-02:** Protótipos Navegáveis | **R** | C | C | I | **A** |
| **DEV-01:** Gerador de Código Único | I | **R** | C | I | **A** |
| **SEC-01:** Criptografia LGPD | I | C | I | **R** | **A** |
| **ACE-01:** Leitura de Tela | C | I | **R** | I | **A** |
| **TST-01:** Testes de Usabilidade | I | I | **R** | I | **A** |

*Legenda — R: Responsável Execução | A: Aprovador | C: Consultado | I: Informado*

---

## 📅 Cronograma e Análise do Caminho Crítico
O cronograma mestre de 44 dias possui a seguinte distribuição temporal e folgas estruturais:

* **UX-01 (Paleta de Alto Contraste):** Duração: 10 dias | Folga: 0 | **Status: Crítico**.
* **UX-02 (Protótipos Navegáveis):** Duração: 5 dias | Folga: 0 | **Status: Crítico**.
* **DEV-01 (Gerador de Código Único):** Duração: 15 dias | Folga: 0 | **Status: Crítico**.
* **SEC-01 (Criptografia LGPD):** Duração: 10 dias | Folga: 0 | **Status: Crítico**.
* **TST-01 (Testes de Usabilidade):** Duração: 4 dias | Folga: 0 | **Status: Crítico**.
* **ACE-01 (Integração Leitura de Tela):** Duração: 7 dias | Folga: **18 dias** | Status: Não Crítico.

---

## 💰 Orçamento Estruturado do Projeto
A composição financeira do teto orçamentário aprovado de **R$ 25.828,43** divide-se nas seguintes camadas matemáticas de controle:

1. **Custo Direto das Atividades (BAC):** **R$ 21.390,00** (Trabalho especializado, licenças e recursos cloud).
2. **Reserva de Contingência (15%):** **R$ 3.208,50** (Destinada a cobrir riscos técnicos identificados na EAP).
3. **Linha de Base dos Custos (Cost Baseline):** **R$ 24.598,50** (Soma do BAC + Reserva de Contingência).
4. **Reserva de Gerenciamento (5%):** **R$ 1.229,93** (Controlada pelo patrocinador para cobrir imprevistos desconhecidos).
Página 3: Qualidade-Seguranca-Acessibilidade.md
Markdown
# 🔒 Padrões de Qualidade, Segurança (LGPD) e Acessibilidade (WCAG)

O Easy Access foi desenvolvido sob rígidos critérios normativos para garantir inclusão total, segurança jurídica e eficiência técnica.

## ⚖️ Diretrizes e Padrões Adotados
* **Acessibilidade:** Seguimento rigoroso das diretrizes internacionais **WCAG 2.1 (Nível AA/AAA)**.
* **Segurança da Informação:** Conformidade total com a Lei Geral de Proteção de Dados (**LGPD**), garantindo a integridade de informações de cadastro e senhas.
* **Usabilidade:** Aplicação dos conceitos de eficácia, eficiência e satisfação contidos na norma **ISO 9241-11**.

---

## 📈 Métricas de Aceitação de Software

As métricas objetivas de sucesso estabelecidas para homologação do software compreendem:

| Atributo Técnico | Métrica de Avaliação | Meta Objetivo | Frequência de Medição |
| :--- | :--- | :--- | :--- |
| **Acessibilidade** | Razão de Contraste Cromático | Mínimo de **7:1** entre texto e fundo | Por tela criada |
| **Funcionalidade** | Taxa de Erro do Leitor de Tela | No máximo **2%** de palavras mal pronunciadas | Por Sprint |
| **Segurança** | Cobertura de Criptografia | **100%** dos dados sensíveis protegidos (CPF/Senha) | Antes do deploy |
| **Desempenho** | Tempo de Geração do Código Único | Inferior a **1.5 segundos** | Por transação |
| **Satisfação** | Taxa de Sucesso da Tarefa (Idosos) | Superior a **90%** de conclusão sem ajuda externa | No Teste Final |

---

## ✅ Checklist de Qualidade (Lista de Verificação)
Critérios obrigatórios aplicados antes da liberação de pacotes técnicos para o ambiente de produção:

* [ ] **CHK-01:** Todos os botões possuem rótulos descritivos (*labels*) textuais adaptados para leitura de áudio? (Essencial para ACE-01).
* [ ] **CHK-02:** O algoritmo do Gerador de Código Único evitou qualquer duplicidade em uma simulação de estresse de 10.000 testes consecutivos? (Validação de DEV-01).
* [ ] **CHK-03:** Os registros no banco de dados estão completamente ilegíveis se consultados sem a devida chave de descriptografia? (Validação de SEC-01).
* [ ] **CHK-04:** A folha de estilos permite o aumento de fontes em até 200% sem que haja quebra de layout ou sobreposição de componentes? (Norma de Acessibilidade).
* [ ] **CHK-05:** O fluxo operacional exibe obrigatoriamente o Termo de Consentimento da LGPD coletando o aceite do usuário? (Requisito Legal).