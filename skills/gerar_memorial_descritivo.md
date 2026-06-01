# Skill: Gerar Memorial Descritivo de Projeto Fotovoltaico

> Prompt reutilizável para o agente gerar o memorial descritivo completo de um projeto.
> Preencher as variáveis entre colchetes antes de executar.

---

## Como usar

Copie o prompt abaixo, substitua todas as variáveis `[ENTRE COLCHETES]` com os dados
reais do projeto e envie para o agente.

---

## Prompt

```
Gere um memorial descritivo técnico completo para um projeto de sistema fotovoltaico
conectado à rede (SFCR) com as seguintes especificações:

**Dados da unidade consumidora:**
- Titular: [NOME DO CLIENTE]
- Endereço: [ENDEREÇO COMPLETO]
- Número da UC: [NÚMERO DA UC NA EQUATORIAL]
- Classe tarifária: [RESIDENCIAL / COMERCIAL / RURAL]
- Consumo médio mensal: [X kWh/mês]

**Sistema fotovoltaico:**
- Potência total instalada: [X kWp]
- Número de módulos: [X unidades]
- Módulo: [FABRICANTE + MODELO] — [X Wp] por unidade
- Inversor: [FABRICANTE + MODELO] — [X kW] de potência nominal
- Configuração do arranjo: [X séries × X paralelos]
- Local de instalação: [TIPO DE TELHADO / SOLO] com orientação [NORTE/NORDESTE/etc.] e inclinação [X°]

**Dados técnicos:**
- Irradiação solar local (Maceió/AL): [X kWh/m²/dia] — fonte: CRESESB
- Geração estimada anual: [X kWh/ano]
- Tensão máxima do arranjo (Voc): [X V]
- Corrente de curto-circuito (Isc total): [X A]

**Responsável técnico:**
- Engenheiro Eletricista: [NOME]
- CREA: [NÚMERO DO CREA-AL]

O memorial deve conter:
1. Objetivo e descrição geral do sistema
2. Normas técnicas aplicadas (ABNT NBR 16690, NBR 5410, REN ANEEL 1000/2021)
3. Especificações dos equipamentos
4. Descrição do arranjo fotovoltaico
5. Sistema de proteções (DPS, disjuntores, aterramento)
6. Estimativa de geração e economia
7. Considerações de segurança

Formato: texto técnico formal, adequado para protocolo na Equatorial Alagoas.
```

---

## Resultado esperado

O agente deve gerar um texto completo em formato de memorial descritivo,
pronto para ser revisado pelo Engenheiro Eletricista responsável e anexado
ao projeto antes de protocolar na distribuidora.

> ⚠️ Sempre revisar o memorial gerado com o Eng. Eletricista parceiro antes de submeter.
