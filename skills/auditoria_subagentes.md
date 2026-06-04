# Skill: Auditoria de Subagentes — Análise e Relatório

> Prompt reutilizável para auditar qualquer projeto e documentar oportunidades
> de roteamento de modelos. **100% read-only no projeto auditado.**
> O único arquivo criado é o relatório de saída.
>
> **Seguro para projetos em produção.**

---

## Como usar

Cole o prompt abaixo no Claude Code dentro da pasta do projeto que você quer auditar.
Substitua `[CAMINHO_DO_RELATÓRIO]` pelo destino do arquivo de saída.

---

## Prompt

```
Você é um arquiteto de IA analisando este projeto. Sua missão é identificar
oportunidades de roteamento de tarefas para modelos mais baratos (Haiku/Sonnet)
e documentar tudo em um relatório markdown para que o dono do projeto decida,
com calma, o que quer ou não implementar.

## REGRAS ABSOLUTAS
1. NÃO crie, edite ou delete nenhum arquivo do projeto — zero exceções.
2. NÃO proponha ações que dependam de aprovação sua: toda decisão fica com o usuário.
3. O ÚNICO arquivo que você pode escrever é o relatório de saída indicado abaixo.
4. Se encontrar dados sensíveis (chaves de API, credenciais, PII), sinalize no
   relatório e recomende modelo local — não os reproduza no relatório.
5. Ao terminar, diga "Relatório gravado em [caminho]" e pare. Não execute mais nada.

## FASE 1 — LEITURA DO PROJETO (somente Read/Glob/Grep)
Leia os arquivos do projeto e identifique:
- Quais tipos de tarefa se repetem (gerar docs, pesquisar, verificar, calcular, etc.)
- Para cada tipo: volume de output esperado, % rule-based vs. julgamento,
  frequência de uso
- Onde o modelo atual (Sonnet/Opus) está sendo usado em tarefas mecânicas

## FASE 2 — ANÁLISE DE ROTEAMENTO
Para cada categoria de tarefa encontrada, classifique:
- BAIXA complexidade → candidato a Haiku
- MÉDIA complexidade → candidato a Sonnet
- ALTA complexidade → manter Opus/Sonnet atual
Justifique cada classificação em uma linha.
Estime o impacto em tokens/custo se a tarefa for roteada para o modelo mais barato.

## FASE 3 — PROPOSTA DE SUBAGENTES (apenas documentação — nada é criado)
Para os 3 candidatos de maior retorno, documente no relatório:
- Nome sugerido para o subagente
- Descrição (específica o suficiente para roteamento automático)
- Modelo recomendado (haiku | sonnet)
- Ferramentas mínimas necessárias + justificativa de cada uma
- System prompt sugerido (enxuto, em português)
- O conteúdo YAML completo, formatado como bloco de código — pronto para copiar
  e colar se o usuário decidir implementar

## FASE 4 — REVISÃO CRÍTICA
Antes de gravar o relatório, responda no próprio relatório:
- As descrições dos subagentes são distintas o suficiente? Há sobreposição?
- Alguma ferramenta concedida é ampla demais e abre risco?
- Há tarefa classificada como BAIXA que na verdade precisa de julgamento?
- Qual é o risco de implementar cada subagente em produção?

## SAÍDA
Grave o relatório completo em:
  [CAMINHO_DO_RELATÓRIO]

Formato do arquivo: markdown
Nome sugerido: auditoria-subagentes-AAAA-MM-DD.md

Estrutura do relatório:
# Auditoria de Subagentes — [nome do projeto] — [data]

## Resumo Executivo
(3 linhas: o que foi encontrado, maior oportunidade, risco principal)

## Categorias de Tarefa e Classificação
(tabela completa da Fase 1 e 2)

## Proposta de Subagentes
(uma seção por subagente, com YAML em bloco de código)

## Revisão Crítica
(pontos da Fase 4)

## Estimativa de Economia
(por subagente e total mensal estimado)

## Como Implementar (se o usuário decidir avançar)
(instruções passo a passo — o usuário executa, não o agente)
```

---

## Diferenças em relação à versão anterior

| Aspecto | Versão anterior | Esta versão |
|---|---|---|
| Cria arquivos no projeto | Sim, com aprovação | Nunca — zero |
| Ação pendente de aprovação | Sim ("Aprova?") | Não existe — tudo vai para o relatório |
| Seguro em produção | Com cuidado | Sim, sem ressalvas |
| Saída | Chat + aguarda OK | Arquivo markdown permanente |
| Reutilizável sem risco | Parcialmente | Totalmente |
