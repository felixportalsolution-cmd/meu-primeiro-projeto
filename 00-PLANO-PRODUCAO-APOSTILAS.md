# Plano de Produção — Apostilas de Exercícios Psicanalíticos

> Padrão único para as 16 apostilas + instrumentos clínicos. Público: adulto estudando sozinho, sem tutor.

## 1. Princípios pedagógicos (autodidaxia)

1. **Contrato de aprendizagem na abertura** — o leitor sabe, em 1 página, o que saberá fazer ao terminar.
2. **Ciclo: conceito → cena → exercício → registro → releitura.** Nada é apresentado sem aplicação imediata.
3. **Cada exercício autocontido** — instruções completas na própria página (sem dependência de capítulos anteriores), com critério de "o que esperar" e "o que fazer se travar".
4. **Linguagem**
   - Frases curtas (máx. ~20 palavras em média).
   - Um conceito técnico novo por parágrafo; definição em linguagem corrente antes do termo técnico.
   - Exemplos concretos antes da abstração; analogias do cotidiano permitidas.
   - Segunda pessoa do singular no exercício ("você"), terceira na teoria.
5. **Atenção espaçada** — recapitulações de 3–5 linhas ao final de cada seção ("Em resumo"); bloco final de revisão por perguntas.
6. **Densidade honesta** — cada página entrega algo; sem gordura retórica, sem promessa vaga.

## 2. Estrutura padrão da apostila (~60–90 p.)

| Bloco | Conteúdo | Páginas |
|---|---|---|
| Capa + ficha | título, subtítulo, "módulo X de 16" | 2 |
| Como usar esta apostila | contrato de aprendizagem, mapa da apostila, orientação de ritmo | 2 |
| Abertura | caso-clínico composto (ficção ética, declarado) que dramatiza o tema | 2 |
| Parte I — Compreender | teoria psicanalítica do tema (fontes primárias + secundárias) | 15–25 |
| Parte II — Reconhecer em si | inventários, escalas de auto-observação, diário | 10–15 |
| Parte III — Exercícios | 12–16 exercícios gradados (imersão → articulação → integração) | 25–35 |
| Parte IV — Aprofundar | leituras comentadas da base + pesquisa (Scielo, Pepsic, DSM-5-TR, NICE) | 4–6 |
| Síntese e revisão | mapa do tema + 10 perguntas de revisão + chaves de reflexão | 3–4 |
| Referências | tudo citado, em ABNT | 2 |

## 3. Regras de citação (contratadas)

- Só fontes reais, verificadas na base (índice nº 1–223) ou pela pesquisa (Scielo/Pepsic/DSM-5-TR/CID-11/NICE).
- Obras não lidas integralmente: citar apenas como "ver cap. X" quando a passagem for verificável no PDF da base; nunca citar de memória.
- Resumos (Bookey), auto-publicados, religiosos, esotéricos, divulgação: **apoio didático interno, jamais citados**.
- Instrumentos protegidos (Beck, DSM): mencionar e referenciar; nunca reproduzir escalas/critérios integrais.
- Não citáveis textualmente: Wolynn (trad. automática), nº 196 (trad. de tradução), OC Winnicott em espanhol.

## 4. Sistema de design (template em `template/apostila-template.html`)

- **Formato**: A4, 1 coluna, margens generosas (leitura prolongada), print-ready.
- **Tipografia**: serifada humanista para texto corrido (leitura longa), sans para rótulos; títulos em hierarquia estrita (H1/H2/H3).
- **Paleta sóbria**: base neutra (quase-preto sobre papel), 1 cor de acento discreta por tema (ex.: azul-petróleo), cinzas para caixas auxiliares. Sem gradientes, sem cores gritantes.
- **Componentes fixos**:
  - caixa "Conceito" (definição destacada)
  - caixa "Exercício" (numerada, com tempo estimado e material necessário)
  - caixa "Registro" (espaço guiado de escrita)
  - caixa "Cuidado/Ética" (limites — quando procurar ajuda)
  - chamada lateral "Em resumo"
  - rodapé de capítulo com referência abreviada
- **Impresso em PDF** via WeasyPrint (CSS @page) — verificações de quebra de página nas caixas.

## 5. Fluxo de produção por apostila

1. Levantamento de fontes na base + pesquisa complementar (com registro das URLs/fontes).
2. Esqueleto aprovado (sumário comentado).
3. Redação Parte I–II → revisão de precisão conceitual e citações.
4. Redação Parte III (exercícios) → revisão de clareza e autocontenção.
5. Montagem no template → PDF → conferência de formatação (quebras, caixas, referências).
6. Entrega via repositório GitHub (branch + PR).

## 6. Estado

- Base de conhecimento: catálogo original (223 materiais / 180 únicos) perdido em reset do ambiente; sobrevivem **41 lotes de upload** em `/mnt/vibefs/uploads/` — catálogo sendo reconstruído progressivamente. Reenvios de materiais perdidos são bem-vindos.
- Fila de OCR: reconstruir sob demanda, na redação de cada apostila.
- Entrega: repositório GitHub `felixportalsolution-cmd/meu-primeiro-projeto` — apostilas 01–02 mescladas via PR #1; apostila 03 em PR #2 (draft).

### Aprovadas
- **Apostila 01 — Ansiedade**: FINAL, 28 p., acento teal `#2f5d62`. QA completo (programático + visual).
- **Apostila 02 — Depressão**: FINAL, 29 p., acento slate `#47566e`. QA completo.
- **Apostila 03 — Dependência Emocional**: FINAL, 30 p., acento vinho suave `#6b4a55` (fundo de caixa `#f5f2f5`). Fontes verificadas por extração direta: Schor (2017), Dias/Winnicott (2021, p. 91 e p. 237), Klein (2023), McWilliams (2014, p. 113 e p. 131), Laplanche e Pontalis (2007, verbete Ideal do eu), DSM-5-TR (menção). Pesquisa externa verificada: Bution e Wechsler (2016), Santos e Camargo (Psicologia USP, 2024), Lemos e Londoño (2006/CDE), Bowlby (1969/2002). QA completo (programático + visual 8/8).
- **Apostila 04 — Baixa Autoestima**: FINAL, 30 p., acento café `#6b5d43` (fundo de caixa `#f6f4ef`). Fontes verificadas por extração direta: Freud OC v.16 *O Eu e o Id* (1923/2011 — aritmética da culpa, monumento, severidade do ideal do eu, reação terapêutica negativa), Fromm *Ter ou ser?* (2002, p. 29 e p. 110), McWilliams (2014, p. 203 e p. 213), Nasio org. *Lições sobre os 7 conceitos cruciais* (1989, cap. narcisismo/S. Le Poulichet), Klein (2023), Laplanche e Pontalis (2007), DSM-5-TR (menção). Pesquisa externa verificada: James (1890, fórmula autoestima = sucesso ÷ pretensões), Rosenberg (1965, "good enough" via Sowislo & Orth 2013), Sowislo e Orth (2013, Psychological Bulletin, modelo de vulnerabilidade), Orth e Robins (2022, American Psychologist). QA completo (programático sem defeitos + visual 8/8).

### Lições técnicas consolidadas
- Quebra de página determinística = `<pdf:nextpage/>`; `page-break-before:always` em `<section>` é não confiável no xhtml2pdf (em `h2`/`h3` inline funciona).
- Scripts de verificação: pagemap (primeira/última linha por página, kickers órfãos) e deepqa (texto fora de margem, título órfão no fim de página, invasão de rodapé); folhas de contato 2×2 para QA visual.
- Detector de caixa quebrada: retângulo colorido tocando o limite inferior (y≈767) sem retângulo correspondente no topo da página seguinte — checar caso a caso (falso positivo = caixa completa que termina perto da margem).
- Modelo de imagem alucina texto pequeno de cabeçalho; confirmar sempre programaticamente.

### Em produção
- **Apostila 05 — Procrastinação e Autossabotagem**: FINAL, 30 p., acento terracota `#7a4a3c` (fundo de caixa `#f7f2ef`). Fontes verificadas por extração direta: Roudinesco e Plon (1998, p. 382, verbete Inibições, sintomas e angústia), Klein (2023 [1932], p. 29, 33 e 81), Zimerman (1999, p. 113 — contra-ego — e p. 378 — auto-sabotagem diante do sucesso), Yalom (2002, citações por ano), Laplanche e Pontalis (2007, benefício secundário), DSM-5-TR (menções TDAH/OCPD). Pesquisa externa verificada: Steel (2007, Psychological Bulletin), Sirois e Pychyl (2013, Social and Personality Psychology Compass), Wohl, Pychyl e Bennett (2010, Personality and Individual Differences), Lay, Knish e Zanatta (1992, Journal of Research in Personality), Brito e Bakos (2013), Enumo e Kerbauy (1999). QA completo (programático sem defeitos + visual 8/8). Lição nova: cabeçalho com título longo (2 temas) exige 6,4 pt sem letter-spacing para terminar na borda do frame (539 pt).

### Próximas
- Apostila 06 — Luto e Perdas.
