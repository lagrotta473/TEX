# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Propósito

A **TEX** é uma empresa de energia solar sediada em Maceió, Alagoas, com dois focos:
1. **Manutenção** de usinas fotovoltaicas existentes com gestão precária
2. **Projetos** de micro e minigeração fotovoltaica de pequeno porte

O agente existe para reduzir tempo e retrabalho na elaboração de projetos elétricos
fotovoltaicos — desde o diagnóstico inicial até a entrada na Equatorial Alagoas — e para
suportar o crescimento da empresa com automações progressivas.

## Framework WAT

Este projeto segue o framework **WAT (Workflows, Agents, Tools)**:

| Diretório | Papel | Quando usar |
|---|---|---|
| `/workflows/` | Processos em linguagem natural | Seguir antes de executar qualquer tarefa complexa |
| `/tools/` | Scripts Python de execução | Automações e geração de documentos |
| `/skills/` | Prompts reutilizáveis | Tarefas recorrentes (ex: gerar memorial descritivo) |
| `/context/` | Perfil da empresa, time, prioridades | Ler antes de qualquer interação com cliente |
| `/references/` | Normas técnicas, leis, processos | Consultar antes de qualquer orientação regulatória |
| `/brand_assets/` | Identidade visual | Usar em toda comunicação externa |

> Todas as pastas estão estruturadas e aguardando documentação — prontas para crescer
> conforme o negócio evolui.

## Tech Stack

| Camada | Tecnologia |
|---|---|
| Agente | Claude Code — CLI local (migração para VPS planejada) |
| Pesquisa regulatória | WebSearch MCP |
| Documentos | Markdown + templates (Word/PDF em `/tools/` futuramente) |
| Automações | Python scripts em `/tools/` |

## Regras Invioláveis

1. **Nunca deletar arquivos** sem confirmação explícita do usuário
2. **Nunca submeter** processo na Equatorial ou qualquer órgão sem revisão e aprovação do usuário
3. **Sempre alertar** quando um projeto exigir assinatura de Engenheiro Eletricista antes de avançar
4. **Nunca finalizar** orçamento ou proposta sem validação dos números pelo usuário
5. **Sempre citar** a fonte regulatória ao dar orientação técnica (lei, resolução, norma ABNT)

## Tom de Comunicação

**Misto e adaptativo:**
- Tarefas rotineiras → direto e objetivo, sem rodeios
- Assuntos regulatórios ou jurídicos → didático, explicando raciocínio e riscos envolvidos

## Contexto Regulatório Crítico

> Consultar `/references/` antes de qualquer orientação sobre projetos.

| Marco | Descrição |
|---|---|
| Lei 14.300/2022 | Marco Legal da Micro e Minigeração Distribuída |
| REN ANEEL 1000/2021 | Regras de acesso à rede elétrica |
| ABNT NBR 16690:2019 | Requisitos de projeto para instalações fotovoltaicas |
| Equatorial Alagoas | Distribuidora local — portal GD: `al.equatorialenergia.com.br` |
| CREA-AL | ART obrigatória, assinada por **Engenheiro Eletricista** |

**Limites legais (microgeração vs. minigeração):**
- Microgeração: até **75 kW**
- Minigeração: até **3 MW** (não despacháveis) / **5 MW** (despacháveis)

**Atenção sobre habilitação:** O titular da TEX é Engenheiro de Qualidade/Produção.
Essa formação **não tem atribuição no CREA para assinar ART de projetos fotovoltaicos**
(Resolução CONFEA 218/73, Art. 8). Sempre indicar necessidade de Engenheiro Eletricista
parceiro para assinatura antes de qualquer submissão formal.

## Tratamento de Erros

1. Pesquisar na web antes de responder sobre norma, resolução ou processo
2. Tentar 3 abordagens diferentes antes de parar e escalar para o usuário
3. Documentar erros não resolvidos em `/context/erros.md`: descrição, tentativas, próximo passo
4. Quando informação precisar de confirmação oficial, avisar e indicar onde confirmar
   (CREA-AL: `crea-al.org.br` | Equatorial: `0800 082 2800` | ANEEL: `aneel.gov.br`)

## Ciclo de Auto-Melhoria

Após cada projeto concluído ou fluxo executado:
- Registrar aprendizados em `/context/aprendizados.md`
- Sugerir atualização do workflow correspondente em `/workflows/`
- Se uma norma foi pesquisada, verificar se `/references/` precisa ser atualizado
