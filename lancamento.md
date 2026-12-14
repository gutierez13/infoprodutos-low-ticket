# Plano de Lançamento & Rotina de Métricas (Pilotos Low-Ticket R$ 27)

## 1. Publicação e Deploy (Saindo do Localhost)
Para expor as páginas que estão rodando em `http://127.0.0.1:8000/` para a internet pública, utilize uma das seguintes hospedagens estáticas gratuitas via CLI ou painel web:
- **Vercel:** Importe o diretório `c:\Projetos` ou utilize `vercel` via terminal na raiz.
- **Netlify:** Arraste e solte o diretório `c:\Projetos` no painel do Netlify Drop ou use `netlify deploy --prod`.
- **GitHub Pages / Cloudflare Pages:** Conecte o repositório contendo as pastas `piloto-financas/` e `piloto-ia/`.

### Rotas Finais Esperadas (Exemplo de Domínio `seudominio.com`):
- **Finanças (Principal):** `https://seudominio.com/piloto-financas/index.html`
- **Finanças (Variante v2):** `https://seudominio.com/piloto-financas/index-v2.html`
- **Finanças (Obrigado):** `https://seudominio.com/piloto-financas/obrigado.html`
- **IA para Iniciantes (Principal):** `https://seudominio.com/piloto-ia/index.html`
- **IA para Iniciantes (Variante v2):** `https://seudominio.com/piloto-ia/index-v2.html`
- **IA para Iniciantes (Obrigado):** `https://seudominio.com/piloto-ia/obrigado.html`

---

## 2. Rotina de Checagem de Métricas e Disparos
Monitore diariamente os painéis de analytics integrados para garantir o funcionamento do funil:

1. **Google Analytics (GA4 - `G-3JYFQXZ604`):**
   - Acompanhe o evento `begin_checkout_click` para medir quantas pessoas clicaram nos botões de checkout (Cakto).
   - Acompanhe o evento `purchase_thank_you_view` nas páginas de obrigado para aferir conversões bem-sucedidas.

2. **Microsoft Clarity (`zqjjibs816`):**
   - Verifique o custom tag `cta_clicked` para analisar o comportamento de clique nos botões.
   - Verifique o custom tag `thank_you_viewed` ('financas' ou 'ia') para rastrear o fluxo completo dos usuários.
   - Analise os mapas de calor (heatmaps) e gravações de sessão para identificar pontos de atrito e melhorar a conversão.
