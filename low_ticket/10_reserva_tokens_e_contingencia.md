# 10. Estratégia de Economia/Reserva Mensal de Tokens e Contingência

Este documento estabelece o protocolo de gestão de consumo de tokens, reserva mensal para frentes paralelas (como o sistema de mercado financeiro) e planos de contingência caso o limite de taxa/cota atinja o teto operacional.

---

## 1. Princípios de Economia e Foco em Calls (Mercado Financeiro & Low Ticket)
- **Otimização de Contexto:** Como o workspace abriga múltiplos projetos (baixo ticket e mercado financeiro), as interações devem ser cirúrgicas. Evite carregar arquivos excessivos ou desnecessários em uma única chamada.
- **Reserva Mensal de Calls:** O ecossistema de mercado financeiro prioriza automações leves e consultas estruturadas. Para preservar a cota mensal, utilize respostas diretas, incrementais e focadas em blocos funcionais, sem reescrever bases inteiras a menos que estritamente necessário.

---

## 2. Protocolo de Contingência (Estouro de Teto de Tokens)
Caso o consumo encoste no limite de taxa por minuto ou cota mensal durante uma operação sensível:
1. **Alerta Preventivo:** O sistema ou o operador encerra o bloco com segurança.
2. **Acionamento de Rota Reserva:** Caso a rota principal atinja o teto, aciona-se temporariamente uma IA ou chave de contingência reserva para segurar consultas rápidas, leituras de código e execução de scripts até o reset da cota principal.
3. **Retomada no Cline:** Assim que a cota for restabelecida, o fluxo retorna imediatamente para o Cline no VS Code, retomando o planejamento e a execução exatamente do ponto documentado no diário operacional (`02_aprendizados_e_estudos.md`).

---

## 3. Regra de Alerta Preventivo de Mensagem
- Se a complexidade da tarefa acumulada ameaçar a velocidade ou a qualidade, emitiremos um aviso claro solicitando a abertura de uma nova tarefa limpa no Cline, preservando a continuidade e a integridade da base permanente de `low_ticket/`.
