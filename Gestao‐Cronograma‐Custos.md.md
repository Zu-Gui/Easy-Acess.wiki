# 📊 Governança do Projeto: Equipe, Prazos e Custos

Documentação sobre a estrutura organizacional, mapeamento de responsabilidades e as linhas de base de tempo e orçamento do projeto.

## 👥 Equipe e Atribuições Técnicas
[cite_start]O projeto possui um ciclo de vida de desenvolvimento total de **44 dias** conduzido pela seguinte estrutura de pessoal[cite: 66, 82]:

* [cite_start]**Ricardo Menezes (Gerente de Projeto):** Responsável por garantir o cumprimento do cronograma, controle orçamentário e emissão de reportes semanais de status[cite: 49, 66, 166].
* [cite_start]**Beatriz Rocha (Designer UI/UX):** Responsável pela parte visual da interface, paleta de alto contraste e fluxogramas simplificados[cite: 50, 68].
* [cite_start]**Leonardo Farias (Dev. Backend Sênior):** Responsável pelo desenvolvimento do motor de identificação (gerador de código) e robustez do banco de dados[cite: 51, 69, 70].
* [cite_start]**Mariana Costa (Dev. Frontend & Analista de QA):** Responsável por converter os protótipos em código funcional, integrar APIs de áudio e realizar testes de usabilidade eliminando bugs[cite: 52, 53, 71, 72].
* [cite_start]**Henrique Silva (Esp. Segurança - Consultor):** Responsável pela arquitetura de proteção de dados e auditoria de criptografia segundo a LGPD (mobilizado a partir da 3ª semana)[cite: 54, 63, 83].

---

## 🧮 Matriz de Responsabilidade (RACI)
[cite_start]Distribuição de responsabilidades sobre os pacotes críticos de trabalho [cite: 73-74]:

| Atividade do Projeto | Beatriz | Leonardo | Mariana | Henrique | Ricardo |
| :--- | :---: | :---: | :---: | :---: | :---: |
| [cite_start]**UX-01:** Paleta de Contraste [cite: 74] | [cite_start]**R** [cite: 74] | [cite_start]I [cite: 74] | [cite_start]I [cite: 74] | [cite_start]I [cite: 74] | [cite_start]**A** [cite: 74] |
| [cite_start]**UX-02:** Protótipos Navegáveis [cite: 74] | [cite_start]**R** [cite: 74] | [cite_start]C [cite: 74] | [cite_start]C [cite: 74] | [cite_start]I [cite: 74] | [cite_start]**A** [cite: 74] |
| [cite_start]**DEV-01:** Gerador de Código Único [cite: 74] | [cite_start]I [cite: 74] | [cite_start]**R** [cite: 74] | [cite_start]C [cite: 74] | [cite_start]I [cite: 74] | [cite_start]**A** [cite: 74] |
| [cite_start]**SEC-01:** Criptografia LGPD [cite: 74] | [cite_start]I [cite: 74] | [cite_start]C [cite: 74] | [cite_start]I [cite: 74] | [cite_start]**R** [cite: 74] | [cite_start]**A** [cite: 74] |
| [cite_start]**ACE-01:** Leitura de Tela [cite: 74] | [cite_start]C [cite: 74] | [cite_start]I [cite: 74] | [cite_start]**R** [cite: 74] | [cite_start]I [cite: 74] | [cite_start]**A** [cite: 74] |
| [cite_start]**TST-01:** Testes de Usabilidade [cite: 74] | [cite_start]I [cite: 74] | [cite_start]I [cite: 74] | [cite_start]**R** [cite: 74] | [cite_start]I [cite: 74] | [cite_start]**A** [cite: 74] |

*Legenda — R: Responsável Execução | A: Aprovador | C: Consultado | I: Informado* [cite: 75-79]

---

## 📅 Cronograma e Análise do Caminho Crítico
[cite_start]O cronograma mestre de 44 dias possui a seguinte distribuição temporal e folgas estruturais[cite: 66, 193]:

* **UX-01 (Paleta de Alto Contraste):** Duração: 10 dias | Folga: 0 | [cite_start]**Status: Crítico**[cite: 193].
* **UX-02 (Protótipos Navegáveis):** Duração: 5 dias | Folga: 0 | [cite_start]**Status: Crítico**[cite: 193].
* **DEV-01 (Gerador de Código Único):** Duração: 15 dias | Folga: 0 | [cite_start]**Status: Crítico**[cite: 193].
* **SEC-01 (Criptografia LGPD):** Duração: 10 dias | Folga: 0 | [cite_start]**Status: Crítico**[cite: 193].
* **TST-01 (Testes de Usabilidade):** Duração: 4 dias | Folga: 0 | [cite_start]**Status: Crítico**[cite: 193].
* **ACE-01 (Integração Leitura de Tela):** Duração: 7 dias | Folga: **18 dias** | [cite_start]Status: Não Crítico[cite: 193].

---

## 💰 Orçamento Estruturado do Projeto
[cite_start]A composição financeira do teto orçamentário aprovado de **R$ 25.828,43** divide-se nas seguintes camadas matemáticas de controle[cite: 66, 241]:

1. [cite_start]**Custo Direto das Atividades (BAC):** **R$ 21.390,00** (Trabalho especializado, licenças e recursos cloud)[cite: 228, 231].
2. [cite_start]**Reserva de Contingência (15%):** **R$ 3.208,50** (Destinada a cobrir riscos técnicos identificados na EAP)[cite: 230, 231].
3. [cite_start]**Linha de Base dos Custos (Cost Baseline):** **R$ 24.598,50** (Soma do BAC + Reserva de Contingência)[cite: 231, 239].
4. [cite_start]**Reserva de Gerenciamento (5%):** **R$ 1.229,93** (Controlada pelo patrocinador para cobrir imprevistos desconhecidos)[cite: 236, 237, 240].