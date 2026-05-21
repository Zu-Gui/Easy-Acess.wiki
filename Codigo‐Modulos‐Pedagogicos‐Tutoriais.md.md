```markdown
# 📚 Central Pedagógica: Ambiente de Aprendizado e Vídeos

Esta página documenta a arquitetura das interfaces criadas para a capacitação continuada do público-alvo, englobando o consumo de mídia instrucional externa e visualizadores internos.

---

## 📖 1. Matriz de Conteúdos Didáticos (`TelaTutorial.html`)

### 📝 Visão Geral
Módulo estruturado em formato de galeria contendo materiais sobre navegação bancária segura, proteção de dados privados e emissão de documentos públicos.

### 🎯 Requisitos Atendidos
* **Inclusão Digital Dinâmica:** Disponibilização de atalhos para vídeos instrucionais externos integrados à plataforma.

### 🛠️ Destaques de Engenharia Visual
* **Grelha Inclusiva de Mídia (`.grid-tutoriais`):** Disposição baseada em cards que suportam gatilhos de carregamento interno ou hiperlinks configurados com o atributo de destino seguro `target="_blank"`.

### 💻 Código Semântico Base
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
🖼️ 2. Visualizador Isolado de Infográficos (TelaTutorialImage.html)
📝 Visão Geral
Arquivo minimalista construído com o objetivo único de exibir guias visuais e infográficos instrucionais passo a passo em formato de tela inteira.

🛠️ Destaques de Engenharia Visual
Design de Zero Distração: O arquivo remove cabeçalhos, barras laterais, menus ou rodapés. A estrutura foca 100% da viewport do navegador na exibição isolada do arquivo de imagem, permitindo leitura focada para pessoas idosas.

💻 Código Semântico Base
HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tutorial - Easy Acess</title>
    <link rel="stylesheet" href="styletutorialimage.css">
</head>
<body>
    <div class="imagem-tela">
        <img src="TelaLogoimage.jpeg" alt="Infográfico explicativo do tutorial">
    </div>
</body>
</html>