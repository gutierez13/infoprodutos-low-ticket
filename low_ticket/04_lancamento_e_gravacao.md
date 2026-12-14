# 04. Guia de Lançamento, Geração de Criativos por IA e Rastreamento

Este documento consolida o passo a passo definitivo para a subida dos produtos na **Cakto**, a validação técnica de rastreamento (GA4, Microsoft Clarity com meta de ~50% de scroll e UTMs) e a execução da **produção de cortes orgânicos 100% por IA / automação** (sem gravação manual), preservando o orçamento de tokens e o tempo operacional.

---

## 1. Passo a Passo de Subida na Cakto (Piloto 1 & Piloto 2)
1. **Cadastro do Produto Principal (Front):**
   - Acesse o painel da Cakto e crie um novo produto.
   - Defina o preço de venda em **R$ 27,00**.
   - Insira a descrição, arte da capa e configure o link de checkout.
2. **Configuração dos Order Bumps (~50% do Ticket):**
   - Cadastre 3 order bumps contextuais (referência de preço: R$ 14,90 a R$ 19,90 cada).
   - Vincule-os ao checkout do produto principal para exibição pré-pagamento com seleção de 1 clique.
3. **Configuração do Upsell Automático (Pós-Compra):**
   - Configure o One-Click Upsell no valor de **R$ 47,00** logo após a conclusão da compra principal.
4. **Conferência de Margem e Taxas:**
   - O operador humano deve auditar as taxas de transação da Cakto, prazos de saque e retenção para blindar a margem líquida.
5. **Integração do Link na Landing Page:**
   - Copie o link oficial de checkout gerado pela Cakto e cole no botão da Landing Page (`index.html`), garantindo que o script de preservação dinâmica de UTMs esteja ativo.

---

## 2. Teste Rápido de Rastreamento (Pré-Tráfego)
Antes de divulgar qualquer link nas redes sociais, execute o checklist de auditoria técnica:
1. **Google Analytics 4 (GA4):** Verifique se o ID de medição (`G-XXXXXXXXXX`) está ativo na tag `<head>` da Landing Page e se as sessões de teste estão sendo registradas no painel em tempo real.
2. **Microsoft Clarity:** Valide a instalação do script de rastreamento para acompanhar cliques, mapas de calor e monitorar a meta obrigatória de **~50% de profundidade de rolagem (scroll)**.
3. **Validação de Parâmetros UTM:** Acesse a Landing Page usando um link com parâmetros de teste (`?utm_source=teste&utm_medium=organic&utm_campaign=auditoria&utm_content=checkout_clique`) e confirme se os parâmetros persistem corretamente até a página de pagamento da Cakto.

---

## 3. Produção de Criativos 100% por IA (Zero Gravação Manual)
Para eliminar a necessidade de gravar vídeos manualmente, utilize ferramentas de IA e automação para gerar os cortes verticais (20 a 35 segundos, formato 9:16):
- **Roteiro e Gancho:** Utilize os roteiros e ganchos padronizados nos documentos de Low Ticket.
- **Voz Sintética / Narração:** Utilize geradores de voz por IA de alta qualidade e tom natural (ou avatares sintéticos) para ler o gancho e o desenvolvimento.
- **Cenas e Visuais:** Utilize bancos de vídeos de estoque gratuitos, gravações de tela automatizadas ou imagens geradas por IA ilustrando o problema (ex: extratos, telas de IA, checklists).
- **Legendas Dinâmicas Automáticas:** Aplique legendas automáticas grandes e em destaque (verde para finanças, azul para IA) para prender a atenção de quem assiste sem som.
- **Fluxo Automático:** O vídeo gerado por IA é publicado no TikTok, Reels e Shorts com o link na bio contendo a UTM correspondente. O usuário converte na Cakto e recebe o material instantaneamente via webhook.

---

## 4. Divisão Operacional: Cline vs. Humano
- **O que o Cline entregou:** Arquitetura completa de funis, páginas leves em HTML/CSS, textos de VSL, roteiros em lote, matrizes de order bumps, upsells, guias de IA e documentações técnicas.
- **O que depende do Humano:** Geração dos vídeos via ferramentas de IA, inserção dos links reais da Cakto e IDs de GA4/Clarity, conferência final de extratos bancários, taxas e margens.

