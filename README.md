# 💸 App de Organização de Finanças Pessoais com Vibe Coding

Aprenda a **criar soluções com IA** de forma criativa, guiando ferramentas como o **Copilot** e o **Lovable** com uma comunicação simples e natural. O foco é desenvolver o conceito de um **App de Organização de Finanças Pessoais**, mas, acima de tudo, aprender o **jeito Vibe de programar com IA**.

## ✨ O que é Vibe Coding

**Vibe Coding** é uma forma leve e criativa de desenvolver com IA, baseada em **conversas naturais e bem estruturadas**. Você não precisa escrever código linha por linha. Em vez disso, aprende a **guiar a IA** descrevendo suas ideias de forma clara, com **intenção e contexto**. Em outras palavras:

> Você mostra a vibe da sua ideia e a IA transforma em solução (ou em um caminho para ela).

## 🎯 Desafio

Problema: Muitas pessoas não conseguem manter um controle financeiro porque os aplicativos exigem muita entrada de dados manual, e a criação de orçamentos é vista como algo tedioso. 

Precisamos de uma solução que permita **controlar as finanças por meio de uma conversa simples**, com **agentes de IA** capazes de criar **planos de economia personalizados e automatizados**. Você deve utilizar as ideias de **Vibe Coding** e **MVP (Produto Mínimo Viável)** para desenvolver o **conceito de um aplicativo** que resolva o problema citado.

> [!IMPORTANT]
> Você **não precisa construir o código**! O foco está em **usar a IA como sua parceira criativa**, transformando boas ideias e prompts em conceitos funcionais que simulam um produto real.

## 🪄 Etapas do Desafio

### 1. Saber o que Pedir é a Chave! Otimize seus Prompts!

Antes de pedir para a IA "criar um app", é importante definir com clareza o que você quer construir e por quê. Para isso, você vai criar um **PRD (Product Requirements Document)** simplificado, uma especificação que serve como _briefing_ para a IA entender sua ideia.

Um bom PRD deve descrever o problema, quem será beneficiado, as principais funcionalidades e o que você espera que a IA entregue. Use o modelo abaixo como ponto de partida e adapte conforme o seu estilo:

```txt
# Contexto
Quero criar um aplicativo de Organização de Finanças Pessoais que funcione por meio de conversas com o usuário.  
A ideia é facilitar o controle financeiro de forma simples e natural, sem formulários manuais ou planilhas complexas.

# Problema
Muitas pessoas desistem de controlar seus gastos porque os apps atuais exigem muita entrada manual e pouca personalização.  
Quero resolver isso com uma experiência de conversa e recomendações automáticas de economia.

# Público-Alvo
Pessoas que querem começar a organizar suas finanças de forma prática e sem complicação, principalmente iniciantes.

# Funcionalidades-Chave
1. Registrar gastos via chat em linguagem natural.  
2. Classificar automaticamente as transações.  
3. Definir e acompanhar metas financeiras.  
4. Receber dicas de economia do “Agente Financeiro”.  
5. Visualizar relatórios simples e personalizados.

# Entregável da IA
Gerar um plano de MVP com as principais telas, recursos necessários e um esboço de validação inicial.  
Usar tom educativo e linguagem acessível, em português.
```

Depois de preencher o modelo, use o Copilot Web para revisar e melhorar o seu prompt antes de ir ao Lovable. A ideia é lapidar o texto até que ele fique claro, direto e reflita exatamente a sua intenção.

> [!TIP]
> Pense no PRD/Prompt como “o briefing que a IA precisa para entender sua vibe”. Portanto, quanto mais claro e intencional for o texto, mais próximas do ideal serão as respostas da IA.

### 2. Explorando o Lovable na Prática

Com seu PRD pronto e revisado, é hora de colocar a IA em ação. Abra o Lovable, cole seu prompt completo e peça o plano inicial do MVP do seu aplicativo. Como o plano gratuito limita você a 5 interações por dia, seja estratégico:
- Faça perguntas diretas e construtivas, como “crie o fluxo de telas com base nas funcionalidades listadas” ou “gere uma versão resumida do plano de MVP”;
- Priorize clareza nas instruções para aproveitar ao máximo cada resposta;

Durante essa etapa, você pode orientar a IA para três entregas principais:
1. Agente Financeiro: defina o comportamento e o tom de voz de um consultor financeiro pessoal, alinhado ao público e objetivo do app.
2. Fluxo de Telas: peça à IA para gerar o fluxo conceitual de telas com base nas funcionalidades descritas no PRD, simulando a interação por conversa.
3. Plano de MVP: solicite um resumo das 5 funcionalidades principais, dos recursos necessários e um plano de validação inicial (como medir se o app cumpre seu propósito).

> [!TIP]
> Se preferir, você pode fazer tudo com o **Copilot**. O importante é exercitar a habilidade de transformar intenções em instruções claras e testar os limites da IA como parceira criativa.

### 3. Entregando o Desafio na DIO

Finalize seu projeto criando um **repositório no GitHub** (pode ser um **fork** deste).  
No README do seu repositório, inclua:

- Seu **prompt final** (PRD);  
  # 🎯 Produto: App de Finanças Pessoais Conversacional

Crie um aplicativo web completo de organização financeira via chat, com design universal, acessível e responsivo. Stack: **React + Tailwind CSS + Recharts + localStorage**.

---

## 🎨 Design System (aplicar globalmente)

- **Paleta acessível** (contraste AA):
  - Primária: `#0052CC` (azul)
  - Sucesso: `#36B37E` (verde)
  - Alerta: `#FFAB00` (amarelo)
  - Erro: `#DE350B` (vermelho)
  - Neutros: `#1A1A1A` (texto), `#F5F7FA` (fundo), `#FFFFFF` (cards)
- **Tipografia**: Inter ou Roboto, base 16px
- **Cantos**: border-radius 12px em cards e botões
- **Botões**: mínimo 44x44px, foco visível (outline 2px)
- **Espaçamento**: múltiplos de 8px (8, 16, 24, 32)
- **Sombras**: sutis (shadow-sm, shadow-md)

---

## 🧭 Navegação

Layout com **4 abas inferiores** (mobile-first) ou **sidebar lateral** (desktop):
1. 💬 **Chat** (home)
2. 📊 **Resumo** (dashboard + metas)
3. 💡 **Dicas** (agente financeiro)
4. 💰 **Investir** (simulador)

Persistência: **localStorage** com chave `financas_app_v1`.

---

## 💬 ABA 1 — Chat Inteligente (Funcionalidades 1 + 2)

### Interface
- Lista de mensagens (bubbles) com histórico
- Input de texto com placeholder: *"Ex: Gastei 50 no mercado"*
- Botão de envio + botão de microfone (Web Speech API)
- Sugestões rápidas clicáveis: "Café R$10", "Uber R$20", "Mercado R$150"

### Parser (regex + lógica)
Extrair da mensagem do usuário:
- **Valor**: regex `R\$?\s?(\d+[.,]?\d*)` → normalizar para float
- **Descrição**: texto restante após remover valor
- **Data**: se não mencionada, usar hoje (`new Date()`)
- **Tipo**: "gasto" (padrão) ou "receita" (se conter "recebi", "ganhei", "salário")

### Classificação Automática (keywords)
| Categoria | Palavras-chave |
|---|---|
| 🍔 Alimentação | mercado, feira, restaurante, lanche, café, pizza, delivery, ifood |
| 🚗 Transporte | uber, 99, gasolina, ônibus, metrô, estacionamento, taxi |
| 🏠 Casa | aluguel, luz, água, internet, condomínio, mercado (contexto) |
| 🎮 Lazer | cinema, netflix, spotify, bar, festa, show |
| 💊 Saúde | farmácia, médico, dentista, remédio, plano |
| 🛍️ Compras | roupa, sapato, eletrônicos, amazon, mercado livre |
| 💰 Receita | salário, freelance, recebimento, ganhei |
| 📦 Outros | fallback se não classificado |

### Feedback do Bot
Após registrar, exibir mensagem:
> ✅ *"Registrado: R$ 50,00 em Alimentação (mercado) — hoje"*

Se falhar parsing:
> ⚠️ *"Não entendi o valor. Pode reformular? Ex: 'Gastei 50 no mercado'"*

Permitir **editar/excluir** transação (swipe ou botão).

---

## 📊 ABA 2 — Resumo + Metas (Funcionalidades 3 + 5)

### Dashboard
- **Card superior**: Total gasto no mês | Total de receitas | Saldo
- **Gráfico de pizza** (Recharts `PieChart`): distribuição por categoria com legendas
- **Gráfico de barras** (Recharts `BarChart`): gastos dos últimos 6 meses
- **Lista de transações recentes** (últimas 10)

### Metas Financeiras
- Botão "+ Nova Meta"
- Formulário simples: **Nome** + **Valor alvo** + **Prazo (meses)**
- **Barra de progresso**: `(valor_acumulado / meta) * 100`
- **Projeção**: "No ritmo atual, você atingirá a meta em X dias"
- Permitir múltiplas metas (máx. 5 no MVP)

---

## 💡 ABA 3 — Agente Financeiro "Lia" (Funcionalidade 4)

### Personalidade
- Nome: **Lia**
- Tom: encorajador, direto, educativo
- Usa emojis moderados (✅ 💡 🎯)

### Lógica de Insights
Analisar transações do mês e gerar **até 3 dicas** em cards:

| Condição | Dica |
|---|---|
| Categoria "delivery" > 30% do total | 🍔 *"Delivery está pesando: 30% dos seus gastos. Que tal cozinhar mais em casa?"* |
| Meta < 50% atingida e já passou dia 20 | ⏰ *"Sua meta está em risco! Faltam X dias — que tal reduzir gastos extras?"* |
| Economia vs mês anterior > 10% | 🎉 *"Parabéns! Você economizou X% em relação ao mês passado!"* |
| Sem meta cadastrada | 🎯 *"Você ainda não tem uma meta. Que tal começar com R$ 200?"* |
| Categoria "lazer" > 20% | 🎮 *"Lazer está em 20% do orçamento. Equilíbrio é tudo!"* |

### Interface
- Cards com ícone, título, descrição e botão "Entendi"
- Botão "🔄 Gerar novas dicas" (recalcula)
- Se não houver dados suficientes: *"Registre mais gastos para eu te dar dicas personalizadas!"*

---

## 💰 ABA 4 — Simulador de Investimento (Funcionalidade 6)

### Interface
- Inputs: **Valor inicial** + **Aporte mensal** + **Prazo (meses)**
- 3 opções de investimento (cards selecionáveis):
  - 🏦 **Poupança** → 0,4% a.m.
  - 📈 **CDB 100% CDI** → 0,85% a.m.
  - 🏛️ **Tesouro Selic** → 0,9% a.m.

### Cálculo (juros compostos)
```
VF = VI * (1 + taxa)^n + Aporte * [((1 + taxa)^n - 1) / taxa]
```

### Exibição
- **Valor total investido** (VI + aportes)
- **Rendimento total** (VF - total_investido)
- **Valor final** (VF)
- **Gráfico de linha** (Recharts `LineChart`): evolução mês a mês comparando as 3 opções
- **Disclaimer fixo**: ⚠️ *"Simulação educativa com taxas fixas. Não é recomendação de investimento."*

---

## ♿ Acessibilidade Obrigatória (Design Universal)

1. **ARIA labels** em todos os inputs, botões e gráficos
2. **Contraste AA** em todos os textos (testar com WebAIM)
3. **Navegação por teclado**: Tab order lógico, Enter para enviar
4. **Focus visível**: outline 2px em todos os elementos focáveis
5. **role="alert"** em mensagens de erro/sucesso
6. **aria-live="polite"** no chat para novas mensagens
7. **Texto alternativo** em gráficos (Recharts `accessibilityLayer`)
8. **Reduce motion**: respeitar `prefers-reduced-motion`
9. **Touch targets** ≥ 44x44px
10. **Web Speech API** para input por voz (botão de microfone)

---

## 📦 Estrutura de Dados (localStorage)

```javascript
{
  transacoes: [
    { id, valor, descricao, categoria, data, tipo }
  ],
  metas: [
    { id, nome, valorAlvo, prazoMeses, valorAcumulado }
  ],
  config: { nomeUsuario, moeda: 'BRL' }
}
```

---

## ✅ Critérios de Aceite

- [ ] Chat registra transação com 1 frase em português
- [ ] Classificação automática acerta ≥ 80% dos casos comuns
- [ ] Dashboard renderiza gráficos com dados reais
- [ ] Metas calculam progresso corretamente
- [ ] Lia gera dicas baseadas em dados reais
- [ ] Simulador calcula juros compostos corretamente
- [ ] App funciona 100% offline (localStorage)
- [ ] Acessível via teclado e leitor de tela
- [ ] Responsivo (mobile 320px → desktop 1920px)
- [ ] Zero dependência de backend

---

## 🎬 Ordem de Implementação Sugerida

1. Design system + layout base + navegação
2. Módulo de chat com parser e classificação
3. Dashboard com gráficos + metas
4. Módulo de dicas da Lia
5. Simulador de investimento
6. Polimento de acessibilidade e responsividade

link: https://lia-money-compass.lovable.app/

- Prints ou pequenos vídeos das interações com a IA;  
![alt text](image.png)
- Um resumo do que o seu **App de Finanças Pessoais** faz;  
  
  Conversa e registro fácil (Chat / Home)

Você digita ou dita frases naturais como "Gastei 50 no mercado" ou "Recebi 3000 de salário".
A assistente Lia reconhece o valor, a categoria e a data, registrando a transação na hora e permitindo editar ou excluir registros direto no histórico.
Resumo financeiro e metas

Mostra saldo, total de entradas e total de saídas do mês.
Apresenta gráficos visuais da distribuição dos seus gastos por categoria e a evolução dos últimos 6 meses.
Permite criar até 5 metas de economia (com prazo e valor alvo), adicionar novos valores poupados e acompanhar a projeção de conclusão.
Dicas personalizadas da Lia

Analisa automaticamente seus hábitos de consumo locais e gera conselhos práticos e educativos para cortar excessos, equilibrar gastos ou acelerar suas metas.
Simulador de investimentos

Compara o rendimento com juros compostos entre Poupança, CDB (100% do CDI) e Tesouro Selic ao longo do tempo, mostrando quanto foi investido e quanto rendeu.
Privacidade e suporte offline

Todos os seus dados ficam salvos apenas no armazenamento local do seu dispositivo (localStorage), com suporte a funcionamento offline após a primeira visita.

- Uma breve **reflexão sobre o processo**:
  - O que funcionou bem?  
    Começar com um documento de produto bem definido (tom da Lia, cores, acessibilidade, regras locais e fórmulas financeiras) permitiu construir as quatro telas alinhadas à sua visão logo de primeira.
Manter a lógica de cálculo, classificação de frases, metas e juros compostos de forma determinística e isolada facilitou validar o app com 55 testes automatizados e revisar os fluxos principais em telas de 320px até 1920px.
  - O que não funcionou como o esperado?  
    A verificação prática de reabertura offline usando a prévia local da versão de produção esbarrou em um erro do formato de saída do projeto, então essa confirmação ficou pendente para após a publicação e a primeira visita online.
A entrada por voz depende do suporte do navegador do usuário e não pôde ser testada com áudio real neste ambiente.
  - O que aprendeu sobre conversar com IAs?
  Quanto mais claras forem as restrições (como "sem backend", limite de 5 metas, taxas fixas educativas e funcionamento em celular pequeno), menos espaço há para a IA assumir escolhas indesejadas ou complicar o que precisa ser simples.
Vale sempre cobrar verificação real e separar claramente o que foi testado do que ainda depende de validação externa — isso evita surpresas na hora de colocar no ar.

> [!TIP]
> Publique seu repositório e compartilhe o link na plataforma da DIO! Sua entrega é a prova de que você domina o raciocínio de Vibe Coding, mesmo sem escrever uma única linha de código.

## 💬 Conclusão

Vibe Coding é sobre clareza, curiosidade e criatividade, não sobre perfeição técnica. O verdadeiro objetivo aqui é aprender a pensar junto com a IA, transformando ideias em conceitos reais e enxergando a tecnologia como uma extensão do seu raciocínio criativo. Cada interação é um experimento, quanto mais clara for sua intenção, mais surpreendente será o resultado.
