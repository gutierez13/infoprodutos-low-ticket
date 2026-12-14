# 05. Checklist Completo de Pré-Publicação (Sprint de Fim de Ano)

Este documento estabelece o guia operacional definitivo para a validação final, subida e publicação dos pilotos de Low Ticket (`piloto_01_financas` e `piloto_02_ia_iniciantes`) na base pioneira e permanente de `low_ticket/`.

---

## 1. Passo a Passo: Integração de Links de Checkout (Cakto) & UTMs
1. **Geração do Link na Cakto:**
   - Acesse o painel da Cakto, localize o produto principal (Front) de **R$ 27,00** e copie o URL oficial de checkout.
2. **Substituição na Landing Page (`index.html`):**
   - Abra o arquivo `index.html` do piloto correspondente (`piloto_01_financas/index.html` ou `piloto_02_ia_iniciantes/index.html`).
   - Localize o botão principal (`id="checkout-btn"`) e substitua o texto temporário `COLE_AQUI_O_LINK_DA_CAKTO` pelo URL real copiado da Cakto.
3. **Preservação Dinâmica de UTMs:**
   - O script JavaScript embutido no rodapé da página já está configurado para capturar automaticamente os parâmetros de rastreamento da URL (`?utm_source=...&utm_medium=...&utm_campaign=...&utm_content=...`) e repassá-los ao link de checkout no momento do clique, garantindo atribuição correta no GA4.

---

## 2. Instalação e Teste de Rastreamento (GA4 & Microsoft Clarity)
1. **Google Analytics 4 (GA4):**
   - Substitua a string `G-XXXXXXXXXX` no cabeçalho `<head>` da Landing Page pelo ID de medição real da sua propriedade do GA4.
2. **Microsoft Clarity:**
   - Substitua a string `XXXXXXXXXX` no script do Clarity pelo ID real do seu projeto.
   - **Meta de Rolagem (~50% de Scroll):** No painel do Clarity, configure e audite os mapas de calor para garantir que os usuários alcancem pelo menos a metade da página (seção de bônus e order bumps) antes de abandoná-la.
3. **Teste Prático Ponta a Ponta:**
   - Abra a Landing Page em modo anônimo no desktop e no celular.
   - Inspecione o console e o painel de Rede para garantir que os scripts de rastreamento carregam sem erros.
   - Clique no botão de checkout e confirme se o link redireciona para a Cakto preservando as UTMs de teste.

---

## 3. Auditoria Financeira e de Checkout na Cakto
1. **Produto Principal e Bumps:**
   - Confirme se o produto principal está ativo por **R$ 27,00**.
   - Valide se os 3 order bumps (~50% do ticket, entre R$ 14,90 e R$ 19,90) estão vinculados corretamente ao carrinho com opção de seleção em um clique.
2. **Upsell Automático:**
   - Confirme o cadastro do produto de upsell pós-compra por **R$ 47,00**.
3. **Margem Líquida e Faturamento vs. Lucro:**
   - **Aviso do Agente 3:** Faturamento bruto não é lucro líquido. O operador humano deve conferir minuciosamente no painel da Cakto as taxas percentuais e fixas cobradas por PIX e por Cartão de Crédito, prazos de liberação de saldo (saque) e eventuais retenções de garantia.
4. **Prevenção de Reembolso:**
   - Garanta que o webhook de entrega imediata envie os arquivos (PDF e planilhas) ao e-mail do comprador em segundos, reduzindo o atrito pós-venda. Lembre-se: uma venda isolada não valida oferta; a métrica de sucesso exige consistência orgânica com reembolso < 3%.

---

## 4. Plano de Gravação em Lote (Cortes Orgânicos)
1. **Formato e Duração:** Gravação em lote (batch) de vídeos verticais (9:16) com 20 a 35 segundos para TikTok, Reels e Shorts.
2. **Os Primeiros 2 Segundos:** Ataque direto com psicologia reversa ética e contraste comportamental (ex: extrato zerado em dezembro, tela em branco na IA, assinaturas esquecidas).
3. **Zero Atendimento Humano:** Operação 100% orgânica e automatizada. O vídeo entrega o gancho, o link na bio direciona para a LP com UTM, o cliente compra na Cakto e recebe o material sozinho.
4. **Divisão de Papéis:**
   - **O que o Cline fez:** Roteiros em lote (10 variações por piloto), matrizes de VSL, estruturação de páginas, especificações de bumps e guias de auditoria.
   - **O que cabe ao Humano:** Gravação efetiva dos vídeos (com a própria voz/imagem ou avatares), inserção dos links reais da Cakto e IDs de GA4/Clarity, governança financeira, cálculo de margem e publicação nas redes.
