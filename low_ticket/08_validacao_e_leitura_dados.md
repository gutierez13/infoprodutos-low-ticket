# 08. Guia de Validação Pré-Tráfego e Leitura de Dados

Este documento estabelece o protocolo técnico e estatístico para validar o funcionamento do funil de Low Ticket antes de enviar tráfego orgânico, bem como as regras rígidas de leitura de métricas e governança de margem.

---

## 1. Teste de Rastreamento e UTMs Ponta a Ponta
Antes de divulgar qualquer link nas redes sociais, execute o seguinte teste prático em modo anônimo (desktop e celular):
1. **Montagem do Link de Teste:**
   - Utilize uma URL simulada contendo parâmetros UTM completos:
     `https://seudominio.com/piloto_01/?utm_source=tiktok&utm_medium=organic&utm_campaign=financas_fim_de_ano&utm_content=gancho_01_extrato`
2. **Verificação no GA4:**
   - Acesse o relatório em Tempo Real do Google Analytics 4 e confirme se a sessão de teste foi registrada com os parâmetros `utm_source`, `utm_medium`, `utm_campaign` e `utm_content` corretos.
3. **Verificação de Rolagem (Scroll) no Microsoft Clarity:**
   - Navegue pela página simulando o comportamento de um usuário real (rolando até a metade e até o final). Confirme no painel do Clarity se os mapas de calor registram a profundidade de rolagem, com meta inicial de atingir pelo menos **~50% de scroll** na seção de bônus e order bumps.
4. **Teste de Clique no Checkout (Cakto):**
   - Clique no botão de compra (`#checkout-btn`) e verifique na barra de endereços da página de destino da Cakto se os parâmetros UTM foram preservados e repassados com sucesso pelo script JavaScript.

---

## 2. Governança de Margem e Cálculo de Lucro Líquido
- **Faturamento Bruto vs. Lucro Real:** Uma venda de R$ 27,00 mais order bumps na Cakto representa faturamento bruto, e não lucro líquido.
- **Auditoria de Taxas:** O operador humano deve auditar no painel da Cakto as taxas exatas cobradas por transação via PIX e via Cartão de Crédito, além de tarifas de saque e prazos de liberação de saldo.
- **Paciência Estatística:** **É terminantemente proibido alterar o funil ou a oferta por causa de uma venda isolada ou de uma amostra minúscula.** O tráfego orgânico possui variabilidade natural; aguarde um volume consistente de cliques e sessões rastreadas antes de realizar qualquer ajuste.

---

## 3. Divisão de Responsabilidades (Cline vs. Humano)
- **O que o Cline faz (Braço Operacional):**
  - Criação de arquivos de documentação, códigos HTML/CSS ultra-leves, textos de VSL, roteiros em lote com psicologia reversa ética, matrizes de order bumps e upsells.
- **O que cabe ao Humano (Governança & Decisão):**
  - Gravação dos vídeos curtos orgânicos, inserção dos links reais da Cakto e IDs de GA4/Clarity, governança financeira, cálculo de margem e publicação nas redes sociais.
