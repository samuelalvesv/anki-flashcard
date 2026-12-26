---
name: enriquecer-anki
description: >-
  Enriquece notas mineradas (tag:env::dev) no baralho Inglês do Anki e promove
  para env::prod via MCP anki após aprovação do usuário. Use quando o usuário
  pedir para enriquecer cards, revisar notas em env::dev ou subir notas de dev
  para prod.
---

# Enriquecer Notas do Anki (`env::dev` → `env::prod`)

Fluxo obrigatório em **duas fases** separadas por confirmação explícita do usuário. Nenhuma nota ou tag é modificada antes do aval do usuário na Fase 1.

## Fase 1 — Triagem e Proposta (somente leitura)

### 1. Carregar notas pendentes

- Busque todas as notas com `find_notes` usando a query `deck:Inglês tag:env::dev`.
- Se retornar zero notas, informe o usuário e encerre.
- Leia o conteúdo completo das notas encontradas com `notes_info`.
- Para qualquer nota em que você propuser alterar o campo `Palavra`, verifique duplicatas no baralho com `find_notes` usando `deck:Inglês Palavra:"<novo valor>"`.

### 2. Avaliar cada nota

Para cada nota, produza a proposta completa seguindo todos os critérios:

1. **Alvo (`Palavra`) — manter palavra isolada vs. expandir para chunk/expressão:**
   - Avalie se a palavra funciona melhor isolada (substantivos concretos, adjetivos/verbos autônomos) ou expandida para um **chunk/expressão** (*phrasal verb*, *collocation*, estrutura com verbo modal ou expressão idiomática) presente na `Frase` — contornando a limitação do Yomitan de capturar apenas 1 palavra.
   - Destaque explicitamente a recomendação (**Manter** ou **Expandir**) com o motivo em 1 linha.
   - Sinalize se a alteração geraria duplicata no baralho.
2. **`AudioPalavra`:**
   - Preserve sempre o `AudioPalavra` existente, mesmo quando `Palavra` for expandida para um chunk (a palavra originalmente capturada atua como palavra principal do chunk).
   - Se `AudioPalavra` estiver vazio e `Palavra` for uma palavra isolada, sinalize na proposta se é necessário buscar áudio UK.
3. **`AudioFrase` e `Imagem`:**
   - Preserve intactos os valores capturados pelo `asbplayer`.
   - Sinalize se `AudioFrase` estiver ausente (impacta a geração condicional do Card 1 `Listening`).
4. **`Frase`:**
   - Remova ruídos soltos de legenda (quebras quebradas, espaços duplicados) preservando fielmente o que é falado no áudio.
   - Destaque exatamente o alvo aprovado (`Palavra` ou chunk expandido) com `<b>...</b>`.
5. **`IPA`:**
   - Preencha a transcrição fonética em **Inglês Britânico (`en-GB`)** entre barras (ex.: `/wʊd laɪk/` ou `/kəˈmjuːt/`).
6. **`DefinicaoEN`:**
   - Substitua o HTML bruto de dicionário por **1 definição curta e direta em inglês simples (nível A1–A2)** fiel ao sentido exato daquela frase.
7. **`TraducaoPT`:**
   - Escreva a tradução natural do alvo em negrito seguida da tradução contextualizada da frase completa em itálico, em HTML limpo:
     `<strong>Tradução do alvo</strong><br><em>"Tradução natural da frase."</em>`
8. **`Notas`:**
   - Remova restos crus de dicionário (ex.: `vNoun, `).
   - Escreva no máximo 1 dica prática curta (uso, estrutura, *collocation* ou nuance UK/US) ou deixe vazio se nada agregar.
9. **`Fonte`:**
   - Limpe sufixos técnicos (como `.ytsrv3` ou `- Inglês (Reino Unido)`) mantendo título legível e timestamp (ex.: `English Adjective Order — (03:08)`).

### 3. Apresentar proposta e aguardar confirmação

Apresente uma visão clara de **todas** as notas `env::dev` mostrando:
- ID da nota e decisão de alvo (**Manter** ou **Expandir**: `antes → depois`) + motivo + status de duplicata;
- Valores finais propostos para `Palavra`, `IPA`, `Frase`, `DefinicaoEN`, `TraducaoPT`, `Notas` e `Fonte`;
- Confirmação de preservação de `AudioPalavra`, `AudioFrase` e `Imagem`.

**Critério de conclusão da Fase 1:** todas as notas `env::dev` avaliadas e apresentadas ao usuário, aguardando aprovação (total ou com ajustes pontuais) antes de chamar qualquer ferramenta de escrita.

---

## Fase 2 — Deploy (`env::dev` → `env::prod`)

Execute **somente após** a confirmação do usuário (incorporando eventuais ajustes solicitados).

1. **Atualizar campos:** para cada nota aprovada, chame `update_note_fields` (modo `fields` com apenas os campos alterados, preservando `AudioPalavra`, `AudioFrase` e `Imagem`).
   - Se alguma nota estiver aberta no Navegador do Anki e impedir atualização adequada, avise o usuário para fechar/trocar a seleção antes de tentar novamente.
2. **Promover tags:** remova `env::dev` com `tag_remove` e adicione `env::prod` com `tag_add` para os IDs aprovados.
3. **Validar e oferecer sync:** confirme com `find_notes` (`deck:Inglês tag:env::dev`) que as notas aprovadas saíram de `dev`, relate o resumo do deploy e ofereça rodar `sync` com o AnkiWeb.

**Critério de conclusão da Fase 2:** todas as notas aprovadas atualizadas no Anki, promovidas para `env::prod`, verificadas e `sync` oferecido ao usuário.
