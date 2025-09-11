# Desafio do Bootcamp Suzano Python Developer
## Resumo "Criando um Copiloto com Fluxo de conversa Personalizado no Microsoft Copilot Studio".
### 1. Criar um Copiloto em Branco
- Acesse o [Microsoft Copilot Studio](https://copilotstudio.microsoft.com/).
- Dentro de "Agents", clica no botão "+ New agent".
- Define o Name, Description e Instructions.
  Obs.:Ultilizar engenharia de prompt para preencher a Instructions.
### 2. Customizar um tópico
- Em "Topics", clicar no botão "+ Add a topic" e selecionar "From blank".
- Editar o nome do topico e adicionar frases de gartilhos(Ex.: buscar informações de ai builder).
- O editor do fluxo do tópico no Microsoft Copilot Studio oferecem flexibilidade para que desenvolvedores personalizem a interação do chatbot, permitindo:
    - Configurar gatilhos personalizados que ativam respostas sob condições específicas (como palavras-chave, intenções do usuário ou entidades detectadas).
    - Criar respostas contextualizadas para cada situação, assegurando que o assistente responda de maneira relevante ao contexto do diálogo.
    - Adaptar o fluxo de conversa conforme as necessidades do usuário, seja para esclarecer dúvidas, processar solicitações ou guiar etapas complexas.
### 3. Personalizar uma mensagem de erro de tópico
- No editor do fluxo do tópico, adicionar um bloco de mensagem para erros.
- Configurar uma mesagem com o texto claro e amigavél, como:"Desculpe, não entendi. Pode reformular sua pergunta ou tentar de outra forma?".
- Usar variáveis para contextualizar (ex: {User.Name}) se aplicável.
### 4. Aumentar ou diminuir a qualidade da resposta com GenAI
- Na parte respostas generativa, permitir que IA utilize o seu conhecimento geral(ChatGPT).
- Aumentar a qualidade:
    - Respostas mais detalhadas e contextuais, usando mais dados da base de conhecimento.
    - Ideal para cenários complexos ou que exigem profundidade.
- Diminuir a qualidade:
    - Respostas curtas e diretas, evitando informações supérfluas.
    - Útil para interações rápidas ou quando a concisão é prioritária.
### 5.Conclusão
Este conteúdo sintetiza o fluxo de desenvolvimento de um copiloto no Microsoft Copilot Studio, elucidando os passos fundamentais para a construção e customização de    um assistente virtual eficiente. O enfoque recai sobre:
  - Experiência do usuário: Garantir interações intuitivas e satisfatórias durante o diálogo.
  - Controle sobre respostas da IA: Permitir ajustes de precisão e detalhamento conforme o contexto, utilizando recursos de IA Generativa.
      
O processo abrange desde a criação inicial (como definir tópicos, variáveis e entidades) até o refinamento avançado (como mensagens de erro personalizadas e            otimização de respostas), tudo em uma plataforma de low code.
