# Especificação de Bumps e Upsell — Piloto 02 (IA para Iniciantes)

Este documento define a arquitetura de **Order Bumps** e **Upsell Automático** na plataforma Cakto para o Piloto 2, focando em complementar a oferta principal (R$ 27,00) com alta conversão (~50% de adesão nos bumps) e preservação de margem.

---

## 1. Arquitetura de Order Bumps (No Checkout)
Os order bumps aparecem no momento final do pagamento no carrinho da Cakto. Devem custar entre 50% ou menos do valor do produto principal, resolvendo dores imediatas correlacionadas.

- **Order Bump 1 (R$ 14,90): Kit de Automação de E-Mails Profissionais**
  - *Descrição na Página:* "Adicione por apenas R$ 14,90: 30 modelos prontos de e-mails para negociar, cobrar, agradecer e responder clientes difíceis usando IA em segundos."
  - *Entrega:* PDF com templates prontos para copiar e colar.

- **Order Bump 2 (R$ 14,90): Mini-Guia de Criação de Imagens e Apresentações com IA**
  - *Descrição na Página:* "Adicione por apenas R$ 14,90: Aprenda a gerar imagens profissionais e estruturar slides de apresentações em minutos sem saber desenhar."
  - *Entrega:* Mini-guia visual ilustrado.

- **Order Bump 3 (R$ 19,90): Checklist de Produtividade Diária com Assistentes de IA**
  - *Descrição na Página:* "Adicione por apenas R$ 19,90: O sistema passo a passo para delegar tarefas repetitivas do seu dia a dia para a IA e ganhar 5 horas livres por semana."
  - *Entrega:* Checklist executivo de rotina.

---

## 2. Arquitetura de Upsell Automático (One-Click Upsell Pós-Compra)
Apresentado imediatamente após a confirmação do pagamento principal na Cakto, sem necessidade de redigitar dados de cartão (1-Click Buy).

- **Produto de Upsell (R$ 47,00): Caixa de Ferramentas Avançadas — Como Criar um Assistente Pessoal de Produtividade com IA**
  - *Promessa:* "Leve agora a Caixa de Ferramentas Avançadas. Descubra como criar prompts encadeados e treinar um assistente virtual personalizado para gerenciar seus projetos, relatórios e planejamentos sem custos extras."
  - *Lógica de Conversão:* O cliente acabou de comprar o guia básico de R$ 27; o upsell de R$ 47 oferece o "próximo nível natural" (automatização avançada e personalização), elevando o ticket médio (AOV) de forma expressiva.

---

## 3. Diretrizes de Configuração na Cakto
1. **Ativação:** Cadastrar o produto principal em R$ 27,00 na Cakto.
2. **Caixas de Seleção:** Inserir os 3 Order Bumps de forma clara e limpa no checkout.
3. **Upsell:** Configurar a página de pós-compra imediata com o botão de 1 clique para o upsell de R$ 47,00.
4. **Automação de Entrega:** Vincular os webhooks para que o comprador receba os acessos e entregáveis principais + bumps + upsell instantaneamente por e-mail.
