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