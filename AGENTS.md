# AGENTS.md

Diretrizes do repositório `anki-flashcard` — sistema versionado e automatizado para estudo de inglês no Anki.

## Objetivo

- Personalizar o Anki com foco 100% em aquisição de inglês, usando o máximo de recursos nativos úteis ao aprendizado.
- Usar o servidor MCP `anki` (`ankimcp/anki-mcp-server`) como interface principal com a coleção local.
- Automatizar ao máximo a alimentação, o enriquecimento e a manutenção dos flashcards.
- Versionar neste repositório templates (HTML/CSS/JS), schema de Note Types, configurações de baralhos/FSRS e scripts de automação como fonte de verdade.

## Nível atual e acompanhamento

- **Baseline (24/12/2026 — [EF SET `ULFBNU`](https://cert.efset.org/pt/ULFBNU)):** **30/100 (A1 Iniciante)** — Leitura `29 (A1)`, Compreensão oral `30 (A1)`, Escrita `26 (A1)`, Conversação `33 (A2)`.
- **Calibração das definições:** escrever definições em inglês curtas e diretas usando vocabulário simples (nível A1–A2 / *learner-friendly*), evitando termos acadêmicos na explicação; manter a tradução PT-BR recolhida como rede de segurança.
- **Meta de evolução:** refazer o EF SET a cada **6 meses** (próximo: **24/06/2027**) e registrar o histórico de testes e PDFs em `progresso/evolucao.md`.
- **Histórico de estudos:** registrar lições, vídeos e sessões de *comprehensible input* e *shadowing* em `progresso/historico.md` para consulta e análise futura.

## Padrão de estudo

- **Rotina:** 30 min/dia de *comprehensible input* + 10 min/dia de *shadowing*.
- **Volume:** até 5 novas notas (palavras/expressões) por dia.
- **Baralho:** baralho único para inglês (organização complementar por tags), com **Bury Siblings** ativo (novos, revisões e aprendizagem entre dias).
- **Cards gerados por nota (2, nesta ordem):**
  1. **Listening (Card 1):** `Somente Áudio → Definição EN + PT` (primeiro contato pelo ouvido no Dia 1).
  2. **Reconhecimento (Card 2):** `Palavra + Frase (EN) + Áudio → Definição EN + PT` (palavra destacada na frase; áudio também na frente para reforçar a associação som–grafia).
- **Imagem:** exibida **somente no verso** em ambos os cards (evita pista visual na frente e reforça memória episódica no verso).
- **Verso dos cards:** definição em inglês como referência principal e tradução em PT-BR recolhida por padrão (expansível sob demanda).
- **Sotaque padrão:** Inglês Britânico (**UK / `en-GB`**) para IPA e áudio da palavra isolada (com fallback para US caso uma palavra não possua gravação UK).

## Stack de captura e automação

- **Navegador (Chrome):** `asbplayer` (frase + áudio da frase + screenshot) + `Yomitan` (dicionário popup + definição + IPA + áudio da palavra).
- **Ponte no Anki:** `AnkiConnect` (`2055492159`, porta `8765`) para as extensões do Chrome + `AnkiMCP` (`124672614`, porta `3141`) para operação e enriquecimento via agente.
- **Ciclo de vida das notas (tags):** toda nota minerada entra com `env::dev`; após enriquecimento e revisão via `AnkiMCP`, a tag é promovida para `env::prod`.

## Recursos do Anki

- **Adotados:**
  - **FSRS** (algoritmo nativo de repetição espaçada).
  - **Geração Condicional de Cards** (`{{#Campo}}...{{/Campo}}`).
  - **Bury Siblings** (enterrar irmãos para novos, revisões e aprendizagem entre dias / *interday learning*).
  - **Automação de fonética e áudio:** **IPA (UK)**, **áudio da palavra isolada (UK)** e **áudio da frase** via `Yomitan` + `asbplayer` + enriquecimento via `AnkiMCP`.
- **Fora de escopo:**
  - Fallback automático de áudio (TTS).
  - Campos de dica (`{{hint:...}}`).
- **Avaliar futuramente:**
  - Tratamento de *Leeches* (sanguessugas).

## Design e compatibilidade (AnkiWeb-first)

- Projetar templates respeitando primeiro as limitações do **AnkiWeb** (HTML/CSS limpo, responsivo, **apenas tema escuro**, JS mínimo e degradável, sem dependência de add-ons durante a revisão). Garantindo funcionamento pleno no AnkiWeb, a compatibilidade com Desktop e Mobile segue por consequência.

## Operação com MCP `anki`

- O servidor MCP `anki` conecta ao add-on nativo do Anki (`124672614`, `http://127.0.0.1:3141/`).
- Criar, alterar ou remover baralhos, Note Types, notas, mídias ou parâmetros FSRS apenas quando aprovado pelo usuário.
- Quando o usuário utilizar múltiplos dispositivos, oferecer `sync` com o AnkiWeb no início e no fim da sessão (nenhuma outra ferramenta sincroniza automaticamente).
