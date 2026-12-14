# CONTEXTO_PROJETO — Operação Low Ticket / Infoprodutos (R$ 27)

> **Origem e Migração:** Projeto migrado de `C:\Projetos` para `C:\Infoprodutos` para isolamento total do sistema de mercado financeiro (`C:\Projetos\sistema-b3` e ambientes Python `.venv` / `.venv311`). Referências históricas a `c:\Projetos` em `lancamento.md` e `urls-publicas.md` aplicam-se agora a **`C:\Infoprodutos`**.

---

## 1. Visão Geral & Modelo Operacional

- **Modelo de Negócio:** Funil **100% orgânico e automatizado** (vídeos curtos verticais 9:16 com link na bio + UTMs -> Landing Page HTML/CSS ultra-leve -> Checkout Cakto -> Entrega imediata por e-mail / webhook -> Página de Obrigado).
- **Ticket de Entrada (Front):** **R$ 27,00** em ambos os pilotos.
- **Governança (Conselho de 3 Agentes em `low_ticket/00_time_e_regras.md`):**
  1. **Estrategista & Oferta:** Micro-problemas específicos, zero promessas milagrosas, psicologia reversa ética, arquitetura com 3 order bumps (~50% do front) e 1 upsell automático (R$ 47,00).
  2. **Tráfego Orgânico:** Ganchos de contraste nos 2–3 primeiros segundos, vídeos curtos (20–35s) gerados por IA (sem gravação manual), UTMs padronizadas.
  3. **Auditor & Métricas:** Nenhuma publicação sem GA4 + Clarity ativos; paciência estatística (proibido alterar funil por venda isolada); faturamento bruto não é lucro líquido (auditar taxas PIX/Cartão da Cakto); meta de reembolso `< 3%` e scroll `~50%` no Clarity.

---

## 2. IDs de Rastreamento e Links Oficiais (Produção)

| Recurso | Identificador / URL Oficial | Observações |
| :--- | :--- | :--- |
| **Google Analytics 4 (GA4)** | `G-3JYFQXZ604` | Dispara `begin_checkout_click` no clique do CTA e `purchase_thank_you_view` nas páginas `obrigado.html`. |
| **Microsoft Clarity** | `zqjjibs816` | Define custom tags `cta_clicked` (URL do checkout) e `thank_you_viewed` (`'financas'` ou `'ia'`). Meta inicial: `~50%` de profundidade de scroll. |
| **Checkout Cakto — Finanças (R$ 27)** | `https://pay.cakto.com.br/vaqoec2_1439214` | Produto: **Controle Financeiro Prático**. |
| **Checkout Cakto — IA (R$ 27)** | `https://pay.cakto.com.br/b5aka5z_1439260` | Produto: **Inteligência Artificial para Iniciantes**. |

> **Observação importante:**
> - **`piloto-financas/`**, **`piloto-ia/`** e **`low_ticket/index.html`** já estão configurados com os IDs reais (`G-3JYFQXZ604`, `zqjjibs816`) e os links reais da Cakto.
> - Os arquivos anteriores em `low_ticket/piloto_01_financas/index.html`, `low_ticket/piloto_02_ia_iniciantes/index.html` e `low_ticket/07_encaixe_links_e_ids.md` ainda mantêm placeholders (`G-XXXXXXXXXX`, `XXXXXXXXXX`, `COLE_AQUI_O_LINK_DA_CAKTO`). Use **`piloto-financas/`** e **`piloto-ia/`** como base ativa de publicação estática (ou atualize os templates completos em `low_ticket/piloto_01_*` / `piloto_02_*` caso adote a versão com VSL + Bumps + FAQ).

---

## 3. Estrutura Atual de Arquivos (`C:\Infoprodutos`)

```text
C:\Infoprodutos\
├── CONTEXTO_PROJETO.md                # Este guia de handover para IAs
├── followups.md                       # 4 scripts de follow-up (WhatsApp/DM) por piloto
├── lancamento.md                      # Guia de deploy estático (Vercel/Netlify/CF Pages) e rotina GA4/Clarity
├── urls-publicas.md                   # Status de deploy e mapa de rotas estáticas
├── piloto-financas\                   # [PRONTO PARA DEPLOY] Piloto Controle Financeiro (R$ 27)
│   ├── index.html                     # LP principal (GA4 + Clarity + Cakto vaqoec2_1439214)
│   ├── index-v2.html                  # Variante A/B ("Estanque o vazamento...")
│   ├── obrigado.html                  # Confirmação (purchase_thank_you_view + thank_you_viewed='financas')
│   └── criativos.md                   # 5 headlines, 3 roteiros até 30s e 5 legendas
├── piloto-ia\                         # [PRONTO PARA DEPLOY] Piloto IA para Iniciantes (R$ 27)
│   ├── index.html                     # LP principal (GA4 + Clarity + Cakto b5aka5z_1439260)
│   ├── index-v2.html                  # Variante A/B ("Ganhe horas preciosas...")
│   ├── obrigado.html                  # Confirmação (purchase_thank_you_view + thank_you_viewed='ia')
│   └── criativos.md                   # 5 headlines, 3 roteiros até 30s e 5 legendas
└── low_ticket\                        # Documentação permanente, roteiros em lote e moldes completos
    ├── index.html                     # Cópia da LP de Finanças com IDs e link Cakto reais
    ├── 00_time_e_regras.md            # Regras permanentes, divisão Cline vs Humano, 3 agentes
    ├── 01_molde_replicavel.md         # Blueprint de funil + checklist "Novo Piloto em 24h"
    ├── 02_aprendizados_e_estudos.md   # Estratégia temporal, metas e critérios de validação
    ├── 03_execucao_e_metricas.md      # Sprint de 2-3 dias e regras estatísticas
    ├── 04_lancamento_e_gravacao.md    # Passo a passo Cakto, UTMs e produção de vídeos por IA
    ├── 05_checklist_pre_publicacao.md # Checklist de auditoria pré-tráfego
    ├── 06_lote_gravacao_organica.md   # Padrão de vídeos verticais 9:16 gerados 100% por IA
    ├── 07_encaixe_links_e_ids.md      # Folha de cola (ainda com marcadores antigos)
    ├── 08_validacao_e_leitura_dados.md# Protocolo de teste ponta a ponta de UTMs/GA4/Clarity
    ├── 09_banco_cortes_e_variacoes.md # Banco de ganchos curtos (5 finanças + 5 IA)
    ├── 10_reserva_tokens_e_contingencia.md # Protocolo de economia de tokens
    ├── 11_portfolio_ia_criativos.md   # Portfólio extra: 10 roteiros de criativos por IA (R$ 20/un)
    ├── piloto_01_financas\            # Versão expandida ("O Guia Anti-Ralos"): index.html, oferta.md, vsl_e_roteiros.md
    └── piloto_02_ia_iniciantes\       # Versão expandida ("O Guia Sem Mistério"): index.html, oferta.md, bumps_e_upsell.md, entregavel_principal.md, vsl_e_roteiros.md
```

---

## 4. Resumo dos Dois Pilotos (R$ 27)

### Piloto 1 — Controle Financeiro Prático ("O Guia Anti-Ralos")
- **Checkout Cakto:** `https://pay.cakto.com.br/vaqoec2_1439214`
- **Rotas estáticas:** `/piloto-financas/index.html`, `/piloto-financas/index-v2.html`, `/piloto-financas/obrigado.html`
- **Promessa central:** Mapear e cortar gastos invisíveis / 5 ralos financeiros sem planilha complicada, com rotina rápida (5 a 15 minutos) e acesso imediato.
- **Bumps e Upsell planejados (`low_ticket/piloto_01_financas/oferta.md`):**
  - Bump 1 (`R$ 14,90`): Calculador Automático de Juros de Cartão e Parcelamentos
  - Bump 2 (`R$ 14,90`): Guia de Organização do 13º Salário
  - Bump 3 (`R$ 19,90`): Kit de Automação de Gastos em Família
  - Upsell (`R$ 47,00`): Masterclass Prática — Plano de 12 Meses para Blindagem e Reserva de Emergência Real
- **Criativos & Roteiros:**
  - `piloto-financas/criativos.md`: 5 headlines diretas, 3 roteiros curtos até 30s (*O Vazio na Conta*, *Fim de Mês Apertado*, *Adeus Planilha Chata*) e 5 legendas para Reels/TikTok/Shorts.
  - `low_ticket/piloto_01_financas/vsl_e_roteiros.md`: roteiro VSL (2–3 min), 10 variações de ganchos orgânicos e tabela de fila UTM (`utm_campaign=financas_fim_de_ano`).

### Piloto 2 — Inteligência Artificial para Iniciantes ("O Guia Sem Mistério")
- **Checkout Cakto:** `https://pay.cakto.com.br/b5aka5z_1439260`
- **Rotas estáticas:** `/piloto-ia/index.html`, `/piloto-ia/index-v2.html`, `/piloto-ia/obrigado.html`
- **Promessa central:** Dominar ferramentas gratuitas de IA do zero sem saber programar, usando prompts prontos para economizar horas no trabalho e estudos.
- **Bumps e Upsell planejados (`low_ticket/piloto_02_ia_iniciantes/bumps_e_upsell.md`):**
  - Bump 1 (`R$ 14,90`): Kit de Automação de E-Mails Profissionais (30 modelos prontos)
  - Bump 2 (`R$ 14,90`): Mini-Guia de Criação de Imagens e Apresentações com IA
  - Bump 3 (`R$ 19,90`): Checklist de Produtividade Diária com Assistentes de IA
  - Upsell (`R$ 47,00`): Caixa de Ferramentas Avançadas — Como Criar um Assistente Pessoal de Produtividade com IA
- **Criativos & Roteiros:**
  - `piloto-ia/criativos.md`: 5 headlines diretas, 3 roteiros curtos até 30s (*Ganho de Tempo*, *Fobia de Tecnologia*, *Produtividade em 10x*) e 5 legendas para Reels/TikTok/Shorts.
  - `low_ticket/piloto_02_ia_iniciantes/vsl_e_roteiros.md`: roteiro VSL (2–3 min), 10 variações de ganchos orgânicos e tabela de fila UTM (`utm_campaign=ia_iniciantes`).

---

## 5. Scripts de Follow-up (`followups.md`)

Embora o molde em `low_ticket/` priorize funil 100% automatizado sem atendimento humano, `followups.md` mantém **4 mensagens prontas por piloto** (WhatsApp / DM) para recuperação de checkout/interessados já com os links oficiais:
- **Finanças (`https://pay.cakto.com.br/vaqoec2_1439214`):** foco em fechamento de mês, gastos invisíveis em 5 min/dia, valor inferior a uma pizza (`R$ 27`) e acesso imediato.
- **IA (`https://pay.cakto.com.br/b5aka5z_1439260`):** foco em ganhar horas livres sem programar, eliminar tarefas repetitivas, manual direto ao ponto para iniciantes e acesso imediato por `R$ 27`.

---

## 6. Estado Atual & Próximos Passos Imediatos

1. **Deploy Público (`urls-publicas.md` / `lancamento.md`):**
   - Páginas estáticas validadas localmente, aguardando publicação em hospedagem estática (Netlify Drop, Vercel, Cloudflare Pages ou GitHub Pages) — não havia CLIs globais (`vercel`, `netlify`) nem Node/npm instalados na máquina local.
2. **Validação Pós-Deploy:**
   - Configurar redirecionamento pós-compra na Cakto para `/piloto-financas/obrigado.html` e `/piloto-ia/obrigado.html`.
   - Conferir eventos no GA4 (`begin_checkout_click`, `purchase_thank_you_view`) e Clarity (`cta_clicked`, `thank_you_viewed`).
   - Se desejar repassar UTMs dinamicamente até o checkout nas páginas enxutas (`piloto-financas/index*.html` e `piloto-ia/index*.html`), adicionar script JS anexando `window.location.search` ao `href` do `#checkout-cta` (lógica já prevista nos templates completos de `low_ticket/piloto_01_*` e `piloto_02_*`).
3. **Produção e Distribuição Orgânica:**
   - Gerar os vídeos verticais (9:16, 20–35s) via IA usando os roteiros de `criativos.md` / `vsl_e_roteiros.md` e publicar no TikTok, Reels e Shorts com UTMs padronizadas.

