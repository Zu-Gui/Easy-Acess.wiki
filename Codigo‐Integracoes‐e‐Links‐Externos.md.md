<html><head></head><body><response-element class="" ng-version="0.0.0-PLACEHOLDER" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code-block _nghost-ng-c3982469851="" class="ng-tns-c3982469851-314 enable-luminous-code-block ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c3982469851="" class="code-block ng-tns-c3982469851-314 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_91efef60174b7bbf&quot;,&quot;c_ecdea8c5eb474433&quot;,null,&quot;rc_1f5cbe213936642e&quot;,null,null,&quot;pt&quot;,null,1,null,null,1,0]]" data-hveid="0" decode-data-ved="1" data-ved="0CAAQhtANahgKEwiIyJ7IksuUAxUAAAAAHQAAAAAQzwM" style="display: block; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c3982469851="" class="formatted-code-block-internal-container ng-tns-c3982469851-314" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c3982469851="" class="animated-opacity ng-tns-c3982469851-314" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><pre _ngcontent-ng-c3982469851="" class="ng-tns-c3982469851-314" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code _ngcontent-ng-c3982469851="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c3982469851-314 no-decoration-radius" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"># 🌐 Conexões de Infraestrutura: Estratégia de Links Externos Seguros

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
&lt;button class="btn-acessar" 
        onclick="window.open('[https://meu.inss.gov.br/#/login](https://meu.inss.gov.br/#/login)', '_blank')"&gt;
        ACESSAR
&lt;/button&gt;
</code></pre><!----></div></div></div><!----><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><h2 data-path-to-node="57" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">📊 2. Catálogo de Roteamento de Endpoints</h2><p data-path-to-node="58" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">As rotas de redirecionamento mapeadas e ativas nos botões das interfaces compreendem as seguintes URLs de produção oficiais:</p>
Canal de Destino | Arquivo HTML de Origem | Objetivo Operacional | Endpoint de Destino (URL)
-- | -- | -- | --
Caixa Econômica | TelaServico.html | Acesso a contas e pagamentos | https://www.caixa.gov.br/Paginas/home-caixa.aspx
Portal Meu INSS | TelaServico.html | Consulta de extratos e previdência | https://meu.inss.gov.br/#/login
Banco Sicoob | TelaServico.html | Serviços financeiros cooperativos | https://www.sicoob.com.br/
Portal do SUS | TelaServicoSocial.html | Agendamento e cartão de saúde | https://www.gov.br/saude/pt-br
CadÚnico Federal | TelaServicoSocial.html | Consulta e atualização de auxílios | https://cadunico.dataprev.gov.br/#/

</body></html>