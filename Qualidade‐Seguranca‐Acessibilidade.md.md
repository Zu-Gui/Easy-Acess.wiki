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