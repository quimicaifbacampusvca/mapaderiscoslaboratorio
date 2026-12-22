# Mapa de Riscos do Laboratório — README de retomada e planejamento

> **Data de consolidação:** 22/12/2026 (Bahia). Este documento é a referência de transferência de contexto para uma nova abordagem de desenvolvimento. Ele não altera o código, não homologa versões e não aprova condições de segurança física. O [README operacional e histórico](README.md) permanece preservado.

## 1. Identificação e estado de referência

- Repositório oficial: [quimicaifbacampusvca/mapaderiscoslaboratorio](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio).
- Aplicação: [GitHub Pages](https://quimicaifbacampusvca.github.io/mapaderiscoslaboratorio/).
- Linha oficial antes da criação deste documento: `main`, commit `8fa42e4e131e0cfd1f8ef9785782b6d6c40dbeed`, de 22/10/2026. Última evolução funcional publicada nessa linha: UIUX-0.9.3.3.1; o commit seguinte acrescentou matriz de homologação.
- Linha funcional posterior, **não publicada na main**: `fix/c01-e03-inventario-restricoes`, commit `267b1be7b388b6762d81fd6e2543db0c15b7d4ac` (PR #3).
- Não há release formal no repositório oficial consultado. **A versão 1.0.0 não está homologada**.
- Situação: 6 PRs históricos, 4 abertos em rascunho (#1–#4), 2 fechados por merge **na branch do PR #3**, não na main (#5 e #6).
- Repositório experimental relacionado: [qui-x/mapa-riscos-laboratorio](https://github.com/qui-x/mapa-riscos-laboratorio). Não é a fonte oficial de implantação; ver seção 7.

**Objetivo de produto:** oferecer uma ferramenta técnica e pedagógica, sem login, para representar laboratórios em planta métrica, localizar objetos, equipamentos e perigos, revisar a organização espacial e comunicar medidas de prevenção. A visão de evolução é um **Mapa de Riscos Espacial 2D/3D**, com objetos paramétricos, camadas, visualização integrada, análises explicáveis, inventário e relatórios.

Não confundir este projeto com QUI-X/Quimix, SIAB, SILM, Raízes da Matéria ou outros projetos institucionais. O planejamento de outubro determinou desenvolvimento independente.

## 2. Contratos e decisões que precisam ser preservados

| Eixo | Decisão registrada |
|---|---|
| Autenticação | Não exigir login, cadastro ou contas para criar e editar mapas. Não reativar GAS ou gravação anônima em bases remotas. Backend histórico não deve ser alterado ou exposto implicitamente. |
| Privacidade | Projetos permanecem no navegador, sem sincronização automática com Drive/Sheets. A exportação é ação do usuário. Uma eventual colaboração remota exige projeto separado de autorização, não uma escrita pública indiscriminada. |
| Persistência | JSON v4 é formato de intercâmbio e contrato de compatibilidade; preservar coordenadas, dimensões, IDs, flags, grupos, área e objetos. Qualquer evolução exige migração versionada não destrutiva, exportação e recuperação verificadas. |
| Offline | PWA e pacote portátil devem continuar capazes de operar com assets locais; não introduzir dependência de CDN, fontes, analytics ou serviços externos para a edição essencial. |
| Segurança de dados | IndexedDB, autosave, cópia anterior e revisões são complementares; backup JSON externo é indispensável. Não limpar armazenamento do usuário para testes. |
| Métrica | Unidades reais em metros, cotas e régua adaptativa; zoom, estilo gráfico, tema, filtragem e projeção 3D não podem alterar as medidas salvas. |
| Identidade | Direção escolhida: Instrumentação Digital, conceito 3 **Alerta e Precisão**. Manter o significado científico dos símbolos e cores; não usar cor como único indicador. |
| Motor | Preservar editor Canvas 2D e as interações já existentes durante migração gradual. O 3D deve ser uma representação do mesmo domínio, não um conjunto independente de dados inconsistentes. |
| Camadas | Ocultar um objeto no desenho não o exclui do inventário ou das verificações. `locked` significa bloqueio de edição no aplicativo, não condição física de portas/objetos. |
| Segurança laboratorial | Separar representação, alerta geométrico, heurística didática e eventual verificação normativa aplicável. Nunca apresentar uma pontuação como laudo ou certificação. |
| Desenvolvimento | Uma etapa por vez, decisões explicitadas, testes rastreáveis e nenhuma integração funcional à main sem homologação e aprovação. |

## 3. O que existe na linha oficial

### Funcionalidades

- Home sem autenticação: novo projeto, modelos, abrir, importar JSON, continuar trabalho, biblioteca e recuperação.
- Editor 2D Canvas: dimensões reais, gestão de áreas, grade métrica e snap, zoom/pan, cotas e régua adaptativa de 1 m até 1 cm conforme ampliação.
- Catálogo de 23 tipos de objetos: estrutura (parede, porta, janela, circulação); mobiliário (bancada, bancada L, armário, estante); instalações (pia, capela, equipamento); emergência (chuveiro, lava-olhos, extintor, saída); oito riscos (químico, biológico, físico, incêndio, elétrico, ergonômico, radiação e queda/deslizamento).
- Seleção, movimentação, rotação, redimensionamento, duplicação, exclusão, agrupamento e desfazer/refazer; camadas de objetos, bloqueio e visibilidade. A branch de desenvolvimento corrige pontos importantes dessas interações.
- Resumo e relatório didático, alertas geométricos de organização espacial, exportação SVG e JSON v4.
- Persistência local, revisão explícita, biblioteca IndexedDB (até 10 revisões por mapa), recuperação do autosave anterior; migração não destrutiva do localStorage; fallback de salvamento.
- PWA com app-shell estático versionado, instalação conforme suporte do navegador, atualização explícita e sem limpar projetos; distribuição portátil.
- Temas claro/escuro, alto contraste, leitura simples, filtros de cor, fontes ampliadas, movimento reduzido, foco e navegação por teclado; homologação de acessibilidade ainda incompleta.

### Organização técnica

| Caminho | Responsabilidade |
|---|---|
| `index.html`, `css/mapa.css` | Home, editor, ferramentas, diálogos, estilos e estrutura responsiva |
| `js/mapa.js` | Estado, interação, desenho Canvas, áreas, objetos, relatórios e exportação |
| `js/types.js`, `js/geometry.js`, `js/validation.js` | Catálogo, regras de geometria, verificações e validação |
| `js/metric-ruler.js` | Graduação métrica adaptativa |
| `js/architectural-glyphs.js`, `js/lab-glyphs.js`, `assets/svg/` | Representações gráficas técnicas, pictogramas e consistência Canvas/SVG |
| `js/project-library.js`, `js/library-ui.js` | Projetos locais, IndexedDB, revisões e biblioteca |
| `js/accessibility.js`, `js/settings-menu.js`, `js/styled-selects.js`, `css/acessibilidade.css`, `css/temas-contraste.css` | Controles, preferências, contraste e acessibilidade |
| `manifest.webmanifest`, `sw.js`, `js/pwa.js`, `assets/icons/` | Instalação, cache e atualização offline |
| `portable/`, `tools/`, [LEIA-ME-OFFLINE.md](LEIA-ME-OFFLINE.md) | Distribuição e validação do pacote local |
| `tests/`, `qa/` | Smoke tests, contratos, regressões, testes de navegador e relatórios |

A aplicação oficial é HTML/CSS/JavaScript clássico, sem necessidade do toolchain da linha experimental. Para trabalhar localmente: `python3 -m http.server 5500` na raiz e abrir `http://localhost:5500/`. Para uso portátil, seguir LEIA-ME-OFFLINE; a origem fixa de distribuição é `http://127.0.0.1:8765/`. Dados de origens diferentes não sincronizam. Consultar [LICENSE](LICENSE) antes de redistribuição.

## 4. Histórico de desenvolvimento: outubro–dezembro de 2026

### Fase A — Editor sem login e séries UIUX (18–22/10)

A diretriz inicial foi refinamento conservador do editor já existente, sem reconstruir arquitetura, mudar a geometria ou reativar autenticação. A execução foi sequencial por versão.

| Série / data | Escopo e entrega registrada | Commit de referência |
|---|---|---|
| Base, 18/10 | Inicialização e publicação do frontend validado | `6c25aeac`, `a0998d69` |
| Sem login, 18/10 | Acesso direto, retirada de autenticação | `7ac78976` |
| 0.1.0 | Diagnóstico técnico e inventário de defeitos (planejamento) | — |
| 0.2.0 | Proteção contra perda e substituição de projetos; recuperação e JSON | `786849c6` |
| 0.3.0 | Réguas métricas adaptativas, zoom e cotas reais | `83abf151` |
| 0.4.0 | Componentes, modais, foco, teclado e feedback | `5620a6f` |
| 0.5.0 | Responsividade desktop/tablet/mobile | `356c6b73` |
| 0.6.0 | Acessibilidade, atalhos e Home | `b9153524` |
| 0.7.0 | Homologação local condicional, não validação integral em todos os ambientes | `c0c1f1c2`, `be7eeec4` |
| 0.8.0–0.8.1 | Estudo de identidade (cartografia, instrumentação digital, segurança institucional); escolha Alerta e Precisão, Home e editor | `3591f217` |
| 0.8.1.1 | Medições discretas, malha e réguas menos intrusivas | `36cbcf29` |
| 0.8.2 | PWA, manifest, cache estático e atualização controlada | `e710d8bd` |
| 0.8.3 | IndexedDB, biblioteca local e revisões | `6f5681df` |
| 0.8.4 | Pacote portátil offline, launchers e QA | `07353674` |
| 0.9.0 | Fallback de gravação IndexedDB quando localStorage falha | `cecd8965` |
| 0.9.1.1–0.9.1.2 | Home compacta e identidade/escopo do PWA próprio | `bc61deb8`, `558e0a88` |
| 0.9.2 | Biblioteca gráfica de oito pilotos: parede, porta, bancada, bancada L, pia, capela, extintor e risco químico; integração Canvas/SVG/paleta | `6b65fde9`, `1b6905ed` |
| 0.9.2.3–0.9.2.4 | Cabeçalho, configuração de instalação e seletores coerentes | `687a7b1a`, `44a31cee` |
| 0.9.3 | Acessibilidade inspirada no SIAB, sem unir os projetos | `68bccbea` |
| 0.9.3.1–0.9.3.3.1 | Correções de contraste em temas, badges, diálogos e relatório | `2d656f6b`, `eca32d71`, `a37e34a9`, `b7aab532` |
| 22/10 | Roteiro de homologação real H01–H10, sem aprovação 1.0.0 | `8fa42e4e` |

Documentação: [relatório UIUX-0.7.0](qa/RELATORIO-HOMOLOGACAO-UIUX-0.7.0.md), [planejamento identidade/PWA/offline](qa/PLANEJAMENTO-UIUX-0.8.x-IDENTIDADE-PWA-OFFLINE.md), relatórios por versão em [qa/](qa/), [contrato de acessibilidade](qa/CONTRATO-ACESSIBILIDADE-SIAB-PARA-MRL.md) e [matriz H01–H10](qa/HOMOLOGACAO-REAL-UIUX-0.9.3.3.md).

### Fase B — Expansão espacial e arquitetura 2D/3D (28–31/10)

A evolução planejada deixou de ser apenas UI/UX: propôs um produto espacial com domínio métrico compartilhado, organização em camadas, biblioteca 3D, análise de circulação, visualização de riscos qualitativos, inventário e relatórios. A arquitetura seria migrada gradualmente, sem sacrificar o motor 2D, o JSON v4 ou o PWA. Foi estabelecida a agenda de 70 encontros (dez ciclos) e criada uma linha experimental separada com Vite, Tailwind e TypeScript. Não há evidência de que o visualizador 3D completo esteja na main oficial.

### Fase C — Auditoria de engenharia e normas (03–08/11)

- Encontros iniciais C01/E01 e E02: auditoria da base, backup e contrato de compatibilidade JSON v4; não foi localizado aceite formal individual dos dois encontros.
- C01/E03: revisão do inventário, camadas e restrições em PR #3. Ocultação passa a ser apenas visual; bloqueio respeitado em manipulação e operações de grupo; saídas corrigidas; polígonos rotacionados e bancada L composta eliminam falsos positivos na parte vazia; preservação do JSON v4, IndexedDB e PWA.
- C01/E04: auditoria documental de fontes e regras, separando exigências, alertas geométricos e heurísticas. PR #4 contém correções funcionais de terminologia, stepper e sugestões contextuais de EPI. PR #6 registra fontes e revisão documental; concluiu o escopo documental, não uma vistoria. PR #5 recuperou redimensionamento direto por alças.
- C01/E05 foi o próximo encontro previsto: contratos 2D/3D e interfaces de módulo; não há entrega registrada desta etapa na linha oficial.

### Fase D — Consolidação parcial em 05/12 (horário Bahia)

Na madrugada UTC de 06/12 (noite de 05/12 na Bahia), PRs #5 e #6 foram mesclados **no branch do PR #3**. As execuções do branch combinado passaram. A main continuou no commit de outubro até a presente consolidação documental. Em 21/12 foi feita nova revisão de PRs abertos. Não há autorização implícita para integrar os PRs funcionais.

## 5. Inventário dos PRs e das branches

| PR | Estado em 22/12 | Conteúdo | Ação de retomada sugerida |
|---|---|---|---|
| [#1](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/pull/1) | Aberto, draft, mergeable/unstable; `2999b3c3` | Playwright H01–H10, execução local/Pages, C04/P01, artefatos | Aproveitar suíte relevante, explicar as falhas e repetir no candidato consolidado |
| [#2](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/pull/2) | Aberto, draft, mergeable/clean; `a216818c` | Acessibilidade 320px com fonte 200%, CSS/cache | Comparar com correções já presentes no #3; não duplicar mudanças |
| [#3](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/pull/3) | Aberto, draft, mergeable/clean; `267b1be7` | Inventário, geometria, camadas, restrições, PWA, acessibilidade; inclui #5 e #6 | Melhor candidato funcional para auditoria; validar e revisar diferenças antes de decidir a integração |
| [#4](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/pull/4) | Aberto, draft, mergeable:false/dirty; `f35ce1e9` | Regras, stepper, EPI contextual, avisos de heurísticas | Comparar com #6 e #3, resolver somente delta necessário; não fazer merge cego |
| [#5](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/pull/5) | Fechado por merge no #3; 06/12 UTC | Alças, captura de ponteiro, resize em eixos locais do item rotacionado, undo/redo | Preservar e verificar no candidato combinado |
| [#6](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/pull/6) | Fechado por merge no #3; 06/12 UTC | Matriz de normas, aplicabilidade estadual, redação e regressões | Preservar documentos e distinguir aceite documental de homologação |

Os links de código abaixo apontam para branches específicas ou ao histórico existente; não assumem que as mudanças foram publicadas.

| Branch além de main | HEAD observado | Papel |
|---|---|---|
| `qa/homologacao-real-h01-h10` | `2999b3c3` | Suítes de homologação e PR #1 |
| `fix/uiux-0.9.3.3.2-a11y-mobile` | `a216818c` | PR #2 |
| `fix/c01-e03-inventario-restricoes` | `267b1be7` | PR #3, agregador de #5 e #6 |
| `fix/c01-e04-regras-normativas` | `f35ce1e9` | PR #4, com conflito |
| `fix/c01-e03-redimensionamento-canvas` | `32a2744c` | PR #5 |
| `audit/c01-e04-regras-fontes-normativas` | `8b7f7bf5` | PR #6 |
| `fix/c01-e04-integracao-qa` | `f50f77a1` | Teste integrado de resize, normas e responsividade; execução aprovada, não mergeado na main |
| `design/quimix-acento-blender` | `c562f0e6` | Experimento de identidade/animação do Quimix, **fora do planejamento deste produto** |

### Evidências de testes

| Verificação | Resultado registrado | Fonte |
|---|---|---|
| #1, H01–H10 | Falha na execução mais recente consultada | [39721412466](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/actions/runs/39721412466) |
| #1, C04/P01 | Falha na auditoria individual | [39721412462](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/actions/runs/39721412462) |
| #2, regressão estática | Aprovada; PR relata C04 aprovado nos três motores, P01 WebKit/Linux inconclusivo | [39720598928](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/actions/runs/39720598928) |
| #3, contratos e regressões Node | 26/26 suítes na etapa de novembro | [42404094493](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/actions/runs/42404094493) |
| #3, fluxos reais automatizados | 31 fluxos (11 Chromium/10 Firefox/10 WebKit); PWA offline específico no Chromium | [42405039516](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/actions/runs/42405039516) |
| #3, H08 | 6/6 cenários em 390×844 e 1440×900 | [42445785268](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/actions/runs/42445785268) |
| #3, H01–H07/H09–H10 | 24 verificações adicionais, cobertura parcial | [42508606171](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/actions/runs/42508606171) |
| #3, responsividade | 30/30 configurações de viewport/perfil; corrigidos overflow interno e botão de restauração | [42534090356](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/actions/runs/42534090356) |
| #4, revisão normativa | Workflow aprovado na branch | [42535302775](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/actions/runs/42535302775) |
| QA integrado | Workflow aprovado no commit `f50f77a1` | [42535368778](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/actions/runs/42535368778) |
| #6, bases normativas | Workflow aprovado; falha anterior documental corrigida | [42536552221](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/actions/runs/42536552221) |
| #3, após merges | Qualidade e navegadores, ambos success no HEAD `267b1be7` | [47596521937](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/actions/runs/47596521937), [47596521903](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/actions/runs/47596521903) |

Os totais referem-se a suítes e recortes diferentes e não devem ser somados como percentual de homologação. Playwright em viewport móvel não é equivalente a telefone real. Os resultados são históricos; esta consolidação **não reexecutou testes**. Artefatos antigos podem ter expirado.

Relatórios principais na branch do PR #3:

- [Contrato C01/E03](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/blob/fix/c01-e03-inventario-restricoes/qa/CONTRATO-C01-E03-INVENTARIO-RESTRICOES.md)
- [Homologação C01/E03](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/blob/fix/c01-e03-inventario-restricoes/qa/HOMOLOGACAO-C01-E03-2026-11-07.md)
- [Matriz C01/E03 H01–H10](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/blob/fix/c01-e03-inventario-restricoes/qa/HOMOLOGACAO-C01-E03-H01-H10-2026-11-08.md)
- [Contrato de redimensionamento](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/blob/fix/c01-e03-inventario-restricoes/qa/CONTRATO-C01-E03-REDIMENSIONAMENTO.md)
- [Contrato de normas](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/blob/fix/c01-e03-inventario-restricoes/qa/CONTRATO-C01-E04-REGRAS-NORMAS.md)
- [Aplicabilidade CBMBA](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/blob/fix/c01-e03-inventario-restricoes/qa/C01-E04-PASSO-04-APLICABILIDADE-CBMBA.md)
- [Encerramento C01/E04](https://github.com/quimicaifbacampusvca/mapaderiscoslaboratorio/blob/fix/c01-e03-inventario-restricoes/qa/ENCERRAMENTO-C01-E04-2026-11-08.md)

## 6. Limites científicos e normativos — decisões históricas a preservar

A auditoria de 08/11 registrou a necessidade de reavaliar normas aplicáveis com fonte, versão, item, condições e dados reais. Os pontos abaixo são **decisões de engenharia do projeto**, não um parecer atualizado sobre a legislação.

- Não apresentar `10/10` como segurança ou conformidade: somente preenchimento didático dos indicadores representados.
- Não declarar tolerância legal para obstrução de uma saída. O parâmetro de aproximação de 1,2 m, o percentual 40% para sobreposição significativa e a referência didática de 3×3 m são heurísticas, não dimensões ou permissões legais universais.
- Não afirmar que um ícone de extintor, saída, capela, janela ou outro item prova adequação real, inspeção ou manutenção.
- EPI depende da atividade, agente, exposição, compatibilidade e avaliação pertinente; sugestões por categoria não são prescrição. Dosímetro é monitoramento, não proteção por si só.
- Distinguir ocupação, população, trajeto, equipamentos e produtos utilizados; dados ausentes devem resultar em **não avaliado/requer avaliação**, não aprovação automática.
- Consulta documental anterior: NR-1, NR-5, NR-6, NR-9, NR-23, NR-26 e instruções técnicas CBMBA (IT 11, 18, 20, 21, 14, 32, 42 e Decreto estadual 16.302/2015, conforme os documentos históricos). Revisar vigência e aplicabilidade antes de qualquer implementação normativa ou uso institucional.
- Pendências do encerramento C01/E04: classificação real da ocupação, dimensionamento de acessos e lotação, placas/iluminação, especificação e inspeção de extintores, substâncias/carga de incêndio, acessibilidade, motor declarativo versionado, aprovação formal dos PRs.

A aplicação não substitui avaliação de exposição, PGR, laudo, vistoria ou profissionais competentes.

## 7. Linha experimental separada: qui-x/mapa-riscos-laboratorio

A consulta ao segundo repositório confirmou uma base distinta, útil para reaproveitar pesquisa e infraestrutura **após comparação consciente**.

- Main experimental: `913db133242f4edf1d37031c9bc45945ddb61ae8` (31/10/2026).
- [README experimental](https://github.com/qui-x/mapa-riscos-laboratorio/blob/main/README.md): restauração do editor estável sem login, Vite, Tailwind CSS 4 com CSS legado e sem Preflight, TypeScript gradual em `src/domain/`.
- Arquivos `src/domain/asset-contract.ts` e `src/domain/measurements.ts` preparam metadados de assets e conversões métricas. O runtime 2D legado permanece separado.
- [PR #1](https://github.com/qui-x/mapa-riscos-laboratorio/pull/1) e [#2](https://github.com/qui-x/mapa-riscos-laboratorio/pull/2) mesclados nessa linha experimental; [#3](https://github.com/qui-x/mapa-riscos-laboratorio/pull/3) aberto, auditoria **somente documental** da versão com login para avaliar funcionalidades reaproveitáveis sem trazer autenticação, GAS, tokens, salas ou sincronização.
- [Pesquisa de biblioteca 3D](https://github.com/qui-x/mapa-riscos-laboratorio/blob/main/docs/3d-assets-roadmap.md): fontes candidatas UMB Advisors, Innerscene e outras com licenças condicionadas; nenhum asset externo foi incorporado nessa etapa. Validar licença individual, autor, origem, escala, orientação, pivô, envelope, colisão, material, nível de detalhe e pontos de conexão. Não presumir direitos de redistribuição nem medidas a partir da aparência.
- A linha experimental não contém automaticamente as evoluções e garantias da main oficial/PWA/IndexedDB. Não substituir a base oficial por ela sem inventário de diferenças, migração e testes.

## 8. Arquitetura de evolução planejada — ainda não homologada

| Camada | Tecnologia/contrato planejado | Objetivo |
|---|---|---|
| Domínio compartilhado | JavaScript atual + TypeScript interoperável e gradual | Operações em objetos, áreas, coordenadas métricas e metadados independentes da vista |
| Representação 2D | Canvas existente e glifos SVG paramétricos | Preservar edição, seleção, cotas, exportação e compatibilidade |
| Biblioteca 3D | Python + Blender headless; GLB/glTF | Produzir/normalizar modelos, escala, orientação, origem, colisores e níveis de detalhe |
| Visualizador | Babylon.js (proposto) | Cena isométrica, câmera, seleção, propriedades e sincronização com 2D |
| Análise espacial | Geometria, grafo de circulação, resultados explicáveis | Obstáculos, percursos, aproximação e acesso a recursos de emergência sem presumir certificação |
| Riscos | Camadas analíticas qualitativas e cenários educativos | Visualizar grupos de perigo e limitações sem simular exposição quantitativa não comprovada |
| Inventário e relatórios | Metadados vinculados aos objetos, inspeções, alertas, PDF/SVG/JSON | Documentação e acompanhamento; não certificar a instalação física |
| Automação e qualidade | GitHub Actions, Node, Playwright, builds, hashes/artefatos | Testes regressivos de dados, geometria, acessibilidade, offline e builds reproduzíveis |
| Otimização | Rust/WASM somente se necessidade medida | Não introduzir complexidade antes de evidências de desempenho |

Proposta de dependência: domínio versionado → biblioteca paramétrica 2D → ativos 3D → visualizador sincronizado → análises → inventário/relatórios → homologação. É um mapa lógico do plano anterior, não decisão vinculante para a nova abordagem.

## 9. Roadmap histórico completo (70 encontros)

O calendário original foi organizado em dez ciclos de sete encontros, de 03/11/2026 a 05/02/2027, com encontros de 1h30 e blocos ampliados de até 4h. Método A/D/M: **Aprovar / Discutir / Mudar**, revisão inicial, decisões, implementação conjunta com IA e GitHub Actions, documentação e evidências. A agenda é registro de intenção, **não prova de execução**. Datas passadas sem evidência técnica não devem ser contabilizadas como entregas. A nova abordagem poderá redefinir sequência e duração.

| Ciclo | Foco histórico | Estado de evidência |
|---|---|---|
| C01 | Diagnóstico, arquitetura e regras | E03/ E04 avançados em branches; E05 em diante não confirmados |
| C02 | Migração gradual para TypeScript, contratos e validação | Fundações em repositório experimental; não confirmadas na main oficial |
| C03 | Camadas, simbologia, filtros e acessibilidade | Camadas e correções já existem parcialmente; ciclo específico não comprovado |
| C04 | Biblioteca paramétrica, metadados e geometria | Oito pilotos gráficos históricos e correções E03; ciclo específico não comprovado |
| C05 | Pipeline Blender e GLB/glTF | Pesquisa e contrato de assets; geração completa não confirmada |
| C06 | Visualizador 3D e sincronização 2D/3D | Planejado |
| C07 | Análises espaciais e circulação | Planejado; verificações geométricas básicas já existentes |
| C08 | Cenários qualitativos de risco | Planejado |
| C09 | Inventário, inspeções, relatórios e exportação | Planejado como expansão; funções básicas já existentes |
| C10 | Homologação, release, integridade e documentação final | Planejado; homologação 1.0.0 pendente |

<details>
<summary>Lista completa dos 70 encontros planejados (horário da Bahia)</summary>

| Encontro | Data | Intervalo | Tema | Evidência específica |
|---|---|---|---|---|
| C01/E01 | 03/11/2026 | 19:00–20:30 | Auditoria das funções atuais e backup dos projetos | Auditoria e compatibilidade previstas; resultado formal não localizado |
| C01/E02 | 05/11/2026 | 19:00–20:30 | Inspeção do modelo JSON v4 e compatibilidade | Auditoria e compatibilidade previstas; resultado formal não localizado |
| C01/E03 | 07/11/2026 | 15:00–19:00 | Inventário de objetos, camadas e restrições | Implementado em PR #3; homologação pendente |
| C01/E04 | 08/11/2026 | 15:00–19:00 | Revisão das regras de segurança e fontes normativas | Encerrado documentalmente; #6 integrado no #3; #4 aberto |
| C01/E05 | 10/11/2026 | 19:00–20:30 | Planejamento de dados 2D/3D e interfaces de módulo | Planejado; execução específica não confirmada |
| C01/E06 | 12/11/2026 | 19:00–20:30 | Definição de testes de regressão e CI | Planejado; execução específica não confirmada |
| C01/E07 | 14/11/2026 | 15:00–19:00 | Revisão A/D/M e aceite da arquitetura | Planejado; execução específica não confirmada |
| C02/E01 | 15/11/2026 | 15:00–19:00 | Configuração TypeScript com JS interoperável | Planejado; execução específica não confirmada |
| C02/E02 | 17/11/2026 | 19:00–20:30 | Tipos e contratos dos objetos do mapa | Planejado; execução específica não confirmada |
| C02/E03 | 19/11/2026 | 19:00–20:30 | Tipagem das áreas, dimensões e coordenadas | Planejado; execução específica não confirmada |
| C02/E04 | 21/11/2026 | 15:00–19:00 | Tipagem da validação de riscos e objetos | Planejado; execução específica não confirmada |
| C02/E05 | 22/11/2026 | 15:00–19:00 | Estratégia de migração, importação e exportação JSON | Planejado; execução específica não confirmada |
| C02/E06 | 24/11/2026 | 19:00–20:30 | Testes unitários e análise estática no Actions | Planejado; execução específica não confirmada |
| C02/E07 | 26/11/2026 | 19:00–20:30 | Revisão A/D/M e aceite técnico | Planejado; execução específica não confirmada |
| C03/E01 | 28/11/2026 | 15:00–19:00 | Prototipação de camadas e controles | Planejado; execução específica não confirmada |
| C03/E02 | 29/11/2026 | 15:00–19:00 | Camadas de arquitetura e mobiliário | Planejado; execução específica não confirmada |
| C03/E03 | 01/12/2026 | 19:00–20:30 | Camadas de riscos e simbologia acessível | Planejado; execução específica não confirmada |
| C03/E04 | 03/12/2026 | 19:00–20:30 | Ordenação, bloqueio e visibilidade de camadas | Planejado; execução específica não confirmada |
| C03/E05 | 05/12/2026 | 15:00–19:00 | Filtros, legendas e impressão seletiva | Planejado; execução específica não confirmada |
| C03/E06 | 06/12/2026 | 15:00–19:00 | Testes mobile e capturas de regressão | Planejado; execução específica não confirmada |
| C03/E07 | 08/12/2026 | 19:00–20:30 | Revisão A/D/M e aceite visual | Planejado; execução específica não confirmada |
| C04/E01 | 10/12/2026 | 19:00–20:30 | Metadados de bancadas, armários e capelas | Planejado; execução específica não confirmada |
| C04/E02 | 12/12/2026 | 15:00–19:00 | Dimensões, alturas e escala métrica | Planejado; execução específica não confirmada |
| C04/E03 | 13/12/2026 | 15:00–19:00 | Objetos SVG paramétricos em planta | Planejado; execução específica não confirmada |
| C04/E04 | 15/12/2026 | 19:00–20:30 | Regras de encaixe, alinhamento e colisões | Planejado; execução específica não confirmada |
| C04/E05 | 17/12/2026 | 19:00–20:30 | Metadados de equipamentos de emergência | Planejado; execução específica não confirmada |
| C04/E06 | 19/12/2026 | 15:00–19:00 | Testes de geometria, UX e compatibilidade | Planejado; execução específica não confirmada |
| C04/E07 | 20/12/2026 | 15:00–19:00 | Revisão A/D/M e aceite da biblioteca | Planejado; execução específica não confirmada |
| C05/E01 | 22/12/2026 | 19:00–20:30 | Especificação dos modelos GLB/glTF | Planejado; execução específica não confirmada |
| C05/E02 | 24/12/2026 | 19:00–20:30 | Pipeline Python e Blender headless | Planejado; execução específica não confirmada |
| C05/E03 | 26/12/2026 | 15:00–19:00 | Geração de bancadas e armários 3D | Planejado; execução específica não confirmada |
| C05/E04 | 27/12/2026 | 15:00–19:00 | Geração de capelas e equipamentos | Planejado; execução específica não confirmada |
| C05/E05 | 29/12/2026 | 19:00–20:30 | Otimização de geometria e materiais | Planejado; execução específica não confirmada |
| C05/E06 | 31/12/2026 | 19:00–20:30 | Workflow Actions, testes e artefatos | Planejado; execução específica não confirmada |
| C05/E07 | 01/01/2027 | 15:00–19:00 | Revisão A/D/M e aceite dos modelos | Planejado; execução específica não confirmada |
| C06/E01 | 02/01/2027 | 15:00–19:00 | Cena 3D e câmera isométrica | Planejado; execução específica não confirmada |
| C06/E02 | 03/01/2027 | 15:00–19:00 | Carregamento GLB, materiais e escala | Planejado; execução específica não confirmada |
| C06/E03 | 04/01/2027 | 19:00–20:30 | Sincronização de dados da planta 2D com a cena 3D | Planejado; execução específica não confirmada |
| C06/E04 | 05/01/2027 | 19:00–20:30 | Seleção de objetos e painéis de propriedades | Planejado; execução específica não confirmada |
| C06/E05 | 06/01/2027 | 19:00–20:30 | Controles de câmera e acessibilidade do modo 3D | Planejado; execução específica não confirmada |
| C06/E06 | 07/01/2027 | 19:00–20:30 | Testes de desempenho mobile e WebGL | Planejado; execução específica não confirmada |
| C06/E07 | 08/01/2027 | 19:00–20:30 | Revisão A/D/M e aceite do visualizador | Planejado; execução específica não confirmada |
| C07/E01 | 09/01/2027 | 15:00–19:00 | Modelagem do grafo de circulação | Planejado; execução específica não confirmada |
| C07/E02 | 10/01/2027 | 15:00–19:00 | Detecção geométrica de corredores e obstáculos | Planejado; execução específica não confirmada |
| C07/E03 | 11/01/2027 | 19:00–20:30 | Interferências em saídas e aproximações | Planejado; execução específica não confirmada |
| C07/E04 | 12/01/2027 | 19:00–20:30 | Acesso a recursos de emergência | Planejado; execução específica não confirmada |
| C07/E05 | 13/01/2027 | 19:00–20:30 | Resultados explicáveis e referências de verificação | Planejado; execução específica não confirmada |
| C07/E06 | 14/01/2027 | 19:00–20:30 | Testes de cenários e comparação de desempenho | Planejado; execução específica não confirmada |
| C07/E07 | 15/01/2027 | 19:00–20:30 | Revisão A/D/M e aceite das análises | Planejado; execução específica não confirmada |
| C08/E01 | 16/01/2027 | 15:00–19:00 | Modelo de camadas analíticas | Planejado; execução específica não confirmada |
| C08/E02 | 17/01/2027 | 15:00–19:00 | Exibição de categorias e filtros de perigo | Planejado; execução específica não confirmada |
| C08/E03 | 18/01/2027 | 19:00–20:30 | Áreas de influência qualitativas e limitações | Planejado; execução específica não confirmada |
| C08/E04 | 19/01/2027 | 19:00–20:30 | Cenário educativo de derramamento hipotético | Planejado; execução específica não confirmada |
| C08/E05 | 20/01/2027 | 19:00–20:30 | Revisão leve de acessibilidade e conteúdo | Planejado; execução específica não confirmada |
| C08/E06 | 21/01/2027 | 19:00–20:30 | Cenários de circulação e inspeção | Planejado; execução específica não confirmada |
| C08/E07 | 22/01/2027 | 19:00–20:30 | Revisão A/D/M e aceite dos cenários | Planejado; execução específica não confirmada |
| C09/E01 | 23/01/2027 | 15:00–19:00 | Esquema de inventário vinculado à planta | Planejado; execução específica não confirmada |
| C09/E02 | 24/01/2027 | 15:00–19:00 | Fichas de equipamentos e inspeções | Planejado; execução específica não confirmada |
| C09/E03 | 25/01/2027 | 19:00–20:30 | Datas de vencimento e alertas por local | Planejado; execução específica não confirmada |
| C09/E04 | 26/01/2027 | 19:00–20:30 | Geração de relatórios e gráficos | Planejado; execução específica não confirmada |
| C09/E05 | 27/01/2027 | 19:00–20:30 | Revisão leve de documentos e dados | Planejado; execução específica não confirmada |
| C09/E06 | 28/01/2027 | 19:00–20:30 | Exportação PDF/SVG/JSON e testes | Planejado; execução específica não confirmada |
| C09/E07 | 29/01/2027 | 19:00–20:30 | Revisão A/D/M e aceite documental | Planejado; execução específica não confirmada |
| C10/E01 | 30/01/2027 | 15:00–19:00 | Testes completos de dados e compatibilidade | Planejado; execução específica não confirmada |
| C10/E02 | 31/01/2027 | 15:00–19:00 | Testes Chromium, Firefox e WebKit | Planejado; execução específica não confirmada |
| C10/E03 | 01/02/2027 | 19:00–20:30 | Responsividade, acessibilidade e temas | Planejado; execução específica não confirmada |
| C10/E04 | 02/02/2027 | 19:00–20:30 | Integridade PWA e funcionamento offline | Planejado; execução específica não confirmada |
| C10/E05 | 03/02/2027 | 19:00–20:30 | GitHub Actions, SHA-512 e artefatos de release | Planejado; execução específica não confirmada |
| C10/E06 | 04/02/2027 | 19:00–20:30 | Correções priorizadas e conferência final | Planejado; execução específica não confirmada |
| C10/E07 | 05/02/2027 | 19:00–20:30 | Decisão A/D/M, relatório final e entrega | Planejado; execução específica não confirmada |

</details>

## 10. Pendências e critérios antes de retomar a implementação

### P0 — baseline e integridade

- [ ] Fixar os SHAs atuais, comparar main, #1, #2, #3, #4 e branch integrada; registrar o que está em cada uma.
- [ ] Usar cópias de JSON v4 e preservar autosave/IndexedDB, revisões e PWA; testes de migração e round-trip.
- [ ] Resolver/distinguir as mudanças sobrepostas entre #2 e #3 e #4/#6; não fechar PR como redundante sem conferir o delta.
- [ ] Investigar falhas C04/P01 do #1, levando em conta a correção do #2 e a matriz do #3. Confirmar que nenhuma correção posterior reintroduz o defeito.
- [ ] Escolher candidato único de homologação em branch isolada; não mesclar funcionalidades na main por causa deste README.

### P1 — homologação da base 2D

- [ ] Revisar manualmente as evidências dos três navegadores; executar novamente os pontos críticos no candidato consolidado.
- [ ] H01–H10: Home/autosave, recuperação, biblioteca, modelos, substituição/cancelamento, editor populado, relatório didático, acessibilidade, importação inválida/feedback, seletor de área.
- [ ] Viewports 320×568, 390×844, 768×1024, 1024×768 e 1440×900; perfis claro/escuro, alto contraste, leitura simples, fontes 100/150/200%, filtros de cor e teclado.
- [ ] Safari real, Android/iOS físicos, toque e leitor de tela. Não confundir automação com certificação WCAG.
- [ ] PWA instalado, primeira abertura online, recarga offline, atualização explícita e pacote portátil; usar cópias de projetos reais com backup.
- [ ] Verificar redimensionamento de objetos girados, histórico, bloqueio/visibilidade, colisões de bancada L, exportação Canvas/SVG, alertas geométricos e linguagem do relatório.
- [ ] Ordenação deliberada das camadas/z-index é pendência funcional separada.
- [ ] Homologação e decisão de integração explícita; registrar limites e rollback. Não declarar 1.0.0 antes disso.

### P2 — nova arquitetura e planejamento

- [ ] Decidir se a nova abordagem trabalha módulo a módulo, por entregas/protótipos ou outro processo definido pelo responsável.
- [ ] Escolher base e estratégia de reaproveitamento da linha experimental (se pertinente). Não confundir divergência de repositórios com migração automática.
- [ ] Definir interfaces do domínio e contrato 2D/3D, incluindo propriedades, unidades, coordenadas, alturas, rotação e IDs; não migrar dados destrutivamente.
- [ ] Definir modelo de regras com fonte/versionamento, aplicabilidade, evidências e estado não avaliado.
- [ ] Planejar a biblioteca 3D somente com ativos licenciados, metadados e escala real.
- [ ] Atualizar ciclos e critérios de aceite conforme a nova abordagem. O calendário histórico acima é referência de escopo, não obrigação de manter datas.

## 11. Protocolo recomendado para a nova abordagem (proposta para aprovação)

1. **Auditar e decidir**: ler este documento e os PRs, fixar baseline, listar diferenças reais e separar o que deve ser preservado, corrigido, substituído ou descartado.
2. **Definir entregáveis verificáveis**: um problema por PR, identidade do módulo, contrato de entrada/saída, critérios de aceite, arquivos afetados e riscos de regressão.
3. **Provar primeiro o núcleo**: preservar dados e funcionalidades 2D, depois introduzir diferenças arquiteturais de maneira progressiva.
4. **Testar proporcionalmente**: unitários/contratos para alterações de lógica; testes de navegador para mudanças de UI; matriz completa como portão de integração/release, evitando repetições sem benefício.
5. **Homologar e registrar**: resultados reais, evidências, limitações, revisão do responsável e aprovação explícita de integração.
6. **Atualizar este documento** ou seu sucessor a cada ciclo, preservando histórico de decisões e links.

Não é uma instrução para iniciar agora nem aprovação de migração ou merge. A nova abordagem ainda será definida pelo responsável.

## 12. Fontes e limites deste levantamento

- GitHub oficial: árvore da main, histórico de commits, detalhes dos seis PRs, branches e execuções de Actions, consultados em 22/12/2026.
- Documentos históricos pessoais: `PLANO-GERAL-UIUX.md`, `PLANO-MESTRE-UIUX-0.8.x.md`, `ESPECIFICACAO-UIUX-0.9.2-PILOTOS.md`, `UIUX-0.9.2-BIBLIOTECA-GRAFICA-LABORATORIAL.md`, `MRL_C01_E04_auditoria_normativa_2026-11-08.md`, além dos relatórios no GitHub.
- Calendário do projeto: 70 encontros, de 03/11/2026 a 05/02/2027, recuperados pelos títulos e horários.
- Repositório experimental: README, árvore de arquivos, histórico, PRs e roadmap de assets.
- Conversas de planejamento e retomada: escolha de identidade, retirada de login, expansão 2D/3D, auditoria C01/E03–E04 e revisão de PRs de 21/12.

Esta consolidação não comprova a existência ou conclusão de trabalho não publicado/registrado nas fontes. Não foram feitos novos testes, revisão jurídica de normas vigentes, inspeção presencial, alteração de runtime, merge de PR funcional ou modificação do calendário.

**Ponto de retomada:** estabilizar/avaliar os PRs e decidir a estratégia da nova arquitetura a partir de C01/E05, ou redefinir o fluxo com base na nova abordagem do responsável, preservando os contratos comprovados.
