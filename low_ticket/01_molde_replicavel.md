# 01. Molde Replicável — Arquitetura de Funis Low Ticket

Este documento serve como o **blueprint definitivo e padronizado** para a criação, lançamento e escala de qualquer produto low-ticket dentro do ecossistema do Cline.

---

## 1. Anatomia do Funil Low Ticket (100% Orgânico & Automatizado)

Cada produto lançado sob este molde seguirá rigorosamente o fluxo abaixo:

```
[ Vídeos Curtos Orgânicos (Reels/TikTok/Shorts) ]
                     │
            (Link com UTMs no Bio/Legenda)
                     ▼
       [ Landing Page Ultra-Leve (HTML/CSS) ]
                     │
          (VSL Curta / Apresentação Rápida)
                     │
        [ Botão de Checkout Direto ]
                     │
       ┌─────────────┴─────────────┐
       ▼                           ▼
[ Order Bump 1, 2, 3 ]    [ Upsell Automático (Pós-Compra) ]
       └─────────────┬─────────────┘
                     ▼
     [ Página de Obrigado & Entrega Imediata ]
```

---

## 2. Passo a Passo para Criar uma Nova Sub-Oferta (Checklist)

1. **Definição do Micro-Problema:**
   - Escolha uma única dor aguda e urgente. Exemplo incorreto: "Como ficar rico em 2027". Exemplo correto: "Como mapear e cortar os 5 ralos de dinheiro invisíveis antes da virada do ano".
2. **Formatação do Entregável de Alta Utilidade:**
   - O entregável precisa ser consumido em até 20-30 minutos e gerar uma "quick win" (vitória rápida). Formatos: Checklists executáveis, planilhas inteligentes, guias passo a passo em PDF limpo ou mini-aulas diretas ao ponto.
3. **Arquitetura de Order Bumps (3 a 4 itens):**
   - Referência de preço do Front: Ex. R$ 27,00 a R$ 47,00.
   - Order Bumps: Devem custar ~50% ou menos do valor do front (ex: R$ 14,90 a R$ 27,00 cada) e complementar instantaneamente a experiência (ex: templates prontos, calculadoras, scripts de automação, checklists de auditoria).
4. **Upsell Automático:**
   - Uma oferta complementar de nível superior apresentada imediatamente após a conclusão do pagamento principal (one-click upsell), resolvendo o próximo passo natural do cliente.
5. **Copy baseada em Psicologia Reversa Ética:**
   - Evitar promessas milagrosas de enriquecimento fácil ou transformação mágica. Usar o contraste: *"Você trabalha duro, mas o dinheiro some na virada do mês por falta de um filtro simples. Não compre se você quer milagre; compre se quiser um método de 10 minutos para estancar o vazamento."*


---

## 5. Checklist "Novo Piloto em 24h" (Guia Definitivo para Futuros Nichos)

Este checklist padronizado permite lançar qualquer novo produto low-ticket em até 24 horas, mantendo a consistência técnica, o isolamento em `low_ticket/` e a proteção de margem:

1. **Hora 01-04 (Definição & Oferta):**
   - Escolher um micro-problema urgente (sem promessas milagrosas).
   - Definir o preço do front em **R$ 27,00** e estruturar 3 order bumps (~50% do valor) + 1 upsell automático de **R$ 47,00**.
   - Criar a estrutura de pastas (`low_ticket/piloto_XX_nome_do_nicho/`).

2. **Hora 05-10 (Criação de Conteúdo & Copy):**
   - Redigir o roteiro de VSL encurtada (2 a 3 min) baseado em contraste comportamental (psicologia reversa).
   - Produzir 10 variações de ganchos para vídeos curtos (TikTok, Reels, Shorts) com UTMs padronizadas (`utm_source`, `utm_medium`, `utm_campaign`, `utm_content`).

3. **Hora 11-16 (Landing Page & Rastreamento):**
   - Clonar e adaptar o modelo base de `index.html` (leve, sem frameworks pesados, sem WhatsApp).
   - Inserir o script do **Google Analytics 4 (GA4)** e do **Microsoft Clarity** (para monitorar a meta obrigatória de **~50% de profundidade de scroll**).
   - Inserir o script de preservação dinâmica de UTMs no botão de checkout.

4. **Hora 17-22 (Configuração na Cakto & Webhook):**
   - Cadastrar o produto principal, order bumps e upsell na **Cakto**.
   - Conferir taxas de transação, prazos de saque e liberação de saldo para blindar a margem líquida.
   - Testar o webhook e a entrega imediata por e-mail de ponta a ponta.

5. **Hora 23-24 (Lançamento & Monitoramento):**
   - Publicar os primeiros vídeos orgânicos com link na bio.
   - Acompanhar métricas iniciais no Clarity e GA4 sem alterar funil por amostras minúsculas.

---

## 3. Identidade Visual e Consistência de Página
- **Páginas Leves:** Desenvolvidas em HTML/CSS puro, sem frameworks pesados de carregamento lento. Meta de PageSpeed > 95 em mobile.
- **Visual Sóbrio e Profissional:** Cores de alto contraste (fundo escuro ou claro limpo, tipografia legível, botões de alta destaque). Zero poluição visual, pop-ups irritantes ou contadores falsos de escassez ("últimas 3 vagas").

---

## 4. Replicabilidade para Futuros Pilotos
- **Piloto 1:** Finanças Práticas & Corte de Ralos (Foco em fim de ano).
- **Piloto 2 (Preparado):** Primeiros Passos Práticos em IA para Iniciantes (foco em produtividade real e ferramentas essenciais sem jargão técnico).
- **Piloto N:** O mesmo molde aplica-se a qualquer futuro nicho (produtividade, organização, fitness prático, etc.), mantendo a mesma estrutura de pastas e arquivos.
