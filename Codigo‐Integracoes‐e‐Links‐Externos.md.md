# 🌐 Conexões de Infraestrutura: Estratégia de Links Externos Seguros

Esta página documenta a arquitetura de roteamento externo do front-end, detalhando como o sistema conecta o usuário a portais bancários e governamentais externos de forma monitorada.

---

## 🛡️ 1. Proteção de Fluxo e Redirecionamento Orientado

### 📝 Visão Geral
Design de navegação projetado para evitar que o usuário perca o ponto de origem (o Easy Access) ao acessar um serviço externo de terceiros.

### 🎯 Requisitos Atendidos
* **Prevenção de Desorientação Cognitiva:** Evita que o idoso saia da plataforma por engano, garantindo que ele consiga retornar ao painel principal instantaneamente.

### 🛠️ Destaques de Engenharia Técnica
* **Isolamento de Janelas via Script:** Utilização sistemática do parâmetro de destino `_blank` passado à instrução `window.open()`, forçando a abertura de uma aba secundária isolada no navegador.

### 💻 Código Prático Aplicado
```html
<button class="btn-acessar" 
        onclick="window.open('[https://meu.inss.gov.br/#/login](https://meu.inss.gov.br/#/login)', '_blank')">
        ACESSAR
</button>

<html><head></head><body><h2 data-path-to-node="57" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">📊 2. Catálogo de Roteamento de Endpoints</h2><p data-path-to-node="58" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">As rotas de redirecionamento mapeadas e ativas nos botões das interfaces compreendem as seguintes URLs de produção oficiais:</p>
Canal de Destino | Arquivo HTML de Origem | Objetivo Operacional | Endpoint de Destino (URL)
-- | -- | -- | --
Caixa Econômica | TelaServico.html | Acesso a contas e pagamentos | https://www.caixa.gov.br/Paginas/home-caixa.aspx
Portal Meu INSS | TelaServico.html | Consulta de extratos e previdência | https://meu.inss.gov.br/#/login
Banco Sicoob | TelaServico.html | Serviços financeiros cooperativos | https://www.sicoob.com.br/
Portal do SUS | TelaServicoSocial.html | Agendamento e cartão de saúde | https://www.gov.br/saude/pt-br
CadÚnico Federal | TelaServicoSocial.html | Consulta e atualização de auxílios | https://cadunico.dataprev.gov.br/#/

</body></html>