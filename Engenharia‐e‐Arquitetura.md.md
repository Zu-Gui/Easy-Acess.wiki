# 🛠️ Engenharia de Software e Arquitetura de Código

Esta página documenta a arquitetura técnica das interfaces e as regras de negócio codificadas no front-end do sistema.

## 📁 Mapeamento de Arquivos do Repositório

O ecossistema de arquivos do sistema foi estruturado da seguinte forma:
* `index.html`: Portal público de apresentação do produto, contendo as seções de Início, Como Funciona, Sobre Nós e chamada para ação (CTA) para criação de conta.
* `cadastro.html`: Formulário de registro simplificado focado em usabilidade, coletando Nome Completo, Data de Nascimento, Sexo, E-mail, Telefone e CPF.
* `login.html`: Tela de autenticação unificada que aceita E-mail ou CPF integrado ao campo de senha com máscara de proteção visual.
* `TelaFuncional.html`: Painel central da área logada do usuário (ex: painel da Maria). Contém cards de direcionamento rápido, menu de ações rápidas, alertas de proteção de dados e mural de lembretes importantes (medicamentos, contas e compromissos).
* `TelaServico.html`: Módulo de Serviços Bancários (RF.02) com integração para Caixa Econômica, INSS, Sicoob e opção para adicionar novos bancos em pop-up.
* `TelaServicoSocial.html`: Módulo de Serviços Sociais com acessos diretos integrados ao SUS, INSS, CadÚnico e agendamento público em janela modal.
* `TelaGerenciamentoSenha.html`: Módulo de gerenciamento de senhas (RF.03) com exibição mascarada, reveal de senha, edição e exclusão.
* `TelaConfiguracao.html`: Painel de controle de acessibilidade técnica (recursos visuais e sonoros).
* `TelaPerfil.html`: Interface de visualização dos dados cadastrais protegidos, habilitando a edição assistida.
* `TelaTutorial.html` & `TelaTutorialImage.html`: Central pedagógica de suporte em mídia visual para capacitação do usuário leigo.
* `TelaSuporte.html`: Central de ajuda com FAQs interativos e canais de atendimento (Chat, E-mail e Telefone).

---

## ⚙️ Lógica de Comportamento Front-End (`script.js`)

A interatividade e os recursos de acessibilidade em tempo real foram consolidados através das seguintes funções modulares:

### ♿ Funções de Inclusão e Assistência Visual
* `aumentarFonte()` / `diminuirFonte()`: Modifica dinamicamente a propriedade `fontSize` do corpo do documento para redimensionamento de caracteres.
* `modoEscuro()`: Executa o alternador (`toggle`) da classe CSS `.dark` no corpo do documento para ativação do Alto Contraste.
* `notificacao()`: Aciona o sinalizador de ativação do guia sonoro de leitura de tela ("TalkBack").
* `aumentarVolume()` / `diminuirVolume()`: Controla e atualiza o estado numérico do volume do guia sonoro (escala de 0 a 100).

### 🔑 Funções de Gerenciamento de Credenciais (RF.03)
* `abrirModal()` / `adicionarSenha()`: Manipula o DOM para abrir o formulário de cadastro, validar campos e injetar dinamicamente um novo card estruturado de senhas.
* `mostrarSenha(icone)`: Altera a exibição do elemento de texto entre a máscara genérica (`*****`) e a credencial descriptografada armazenada temporariamente no atributo `data-senha`.
* `excluirSenha(icone)`: Remove o card de credencial correspondente da árvore do DOM.

### 🔍 Funções de Usabilidade e Filtro
* `buscarServico` (Listener): Avalia o campo de busca em tempo real e aplica filtros comparativos utilizando letras minúsculas (`toLowerCase()`). Oculta automaticamente os cards que não correspondem à pesquisa do usuário leigo.