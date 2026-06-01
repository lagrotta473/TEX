# Workflow: Elaboração de Projeto Fotovoltaico

> Seguir este fluxo do início ao fim para cada novo projeto.
> Consultar `/references/` em cada etapa que envolver decisões regulatórias.

---

## Fase 1 — Triagem e Diagnóstico

**Objetivo:** Confirmar viabilidade antes de qualquer compromisso com o cliente.

- [ ] Coletar contas de energia dos últimos 12 meses
- [ ] Identificar a classe tarifária (residencial, comercial, rural, A ou B)
- [ ] Verificar se a unidade está na área de cobertura da Equatorial Alagoas
- [ ] Avaliar o local de instalação (telhado, solo, carport)
  - Tipo de cobertura (cerâmica, metálica, fibrocimento, laje)
  - Orientação solar e inclinação disponível
  - Presença de sombreamento (árvores, caixas d'água, outras edificações)
- [ ] Checar capacidade do ramal de entrada e disjuntor geral
- [ ] Confirmar se o cliente está no regime de compensação (SCEE) ou autoconsumo

**Resultado esperado:** Go / No-go para elaboração do projeto

---

## Fase 2 — Dimensionamento do Sistema

**Objetivo:** Definir a configuração técnica ideal.

- [ ] Calcular o consumo médio mensal (kWh/mês)
- [ ] Definir a potência do sistema (kWp) com base na irradiação local
  → Fonte de irradiação: CRESESB (cresesb.cepel.br) para Maceió/AL
- [ ] Selecionar os módulos fotovoltaicos (potência, fabricante, garantia)
- [ ] Selecionar o(s) inversor(es) (potência, fabricante, proteções, monitoramento)
- [ ] Definir a configuração do arranjo (séries × paralelos)
- [ ] Verificar compatibilidade elétrica (Voc máximo, Isc, faixa MPPT do inversor)
- [ ] Dimensionar cabos, proteções (DPS, fusíveis, disjuntores) e aterramento
- [ ] Calcular geração estimada anual (kWh/ano) e payback

**Ferramentas:**
- Planilha de dimensionamento em `/tools/` (a criar)
- Simulador do CRESESB ou SolarEdge/Fronius para verificação

---

## Fase 3 — Documentação do Projeto

**Objetivo:** Montar o pacote completo para protocolar na Equatorial.

- [ ] Diagrama unifilar (conforme ABNT NBR 16690:2019)
- [ ] Memorial descritivo — usar skill em `/skills/gerar_memorial_descritivo.md`
- [ ] Planilha de dimensionamento elétrico
- [ ] **Contatar Engenheiro Eletricista parceiro para emissão da ART de Projeto**
  → Ver `/references/crea_al_art.md` para lista de requisitos e como encontrar parceiro
- [ ] Reunir documentos do cliente:
  - Conta de energia (com número da UC)
  - Documento de identificação do titular
  - Comprovante de endereço
  - Documento do imóvel (quando exigido)

---

## Fase 4 — Protocolo na Equatorial Alagoas

**Objetivo:** Submeter o projeto e obter o Parecer de Acesso.

- [ ] Acessar portal: al.equatorialenergia.com.br → Mini e Micro Geração
- [ ] Preencher formulário de Solicitação de Acesso
- [ ] Anexar toda a documentação técnica
- [ ] **⚠️ APROVAÇÃO DO CLIENTE OBRIGATÓRIA antes de protocolar**
- [ ] Registrar o número de protocolo em `/context/`
- [ ] Aguardar Parecer de Acesso (15 dias úteis para microgeração)
- [ ] Se houver pendências, corrigir e reprotocolar

---

## Fase 5 — Execução e Comissionamento

**Objetivo:** Instalar o sistema e conectar à rede.

- [ ] Executar somente após Parecer de Acesso aprovado
- [ ] ART de Execução emitida pelo Eng. Eletricista parceiro
- [ ] Instalação conforme projeto aprovado (sem desvios sem novo protocolo)
- [ ] Testes de comissionamento:
  - Verificar tensão e corrente dos strings
  - Testar proteções (DPS, disjuntores)
  - Confirmar funcionamento do inversor e monitoramento
- [ ] Fotografar instalação finalizada (documentação interna)

---

## Fase 6 — Vistoria e Conexão

- [ ] Solicitar vistoria no portal da Equatorial
- [ ] Acompanhar o técnico da distribuidora na vistoria
- [ ] Troca do medidor convencional por medidor bidirecional
- [ ] Confirmar início da compensação na primeira fatura
- [ ] Entregar ao cliente:
  - Manual de operação e manutenção
  - Documentação completa do projeto (cópia)
  - Orientações sobre leitura do medidor bidirecional

---

## Registros Pós-Projeto

- [ ] Atualizar `/context/aprendizados.md` com observações do projeto
- [ ] Arquivar toda documentação por cliente (nomear pasta: `Cliente_NomeCliente_Data`)
- [ ] Verificar se alguma referência em `/references/` precisa ser atualizada
