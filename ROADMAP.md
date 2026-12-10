# Roadmap do Art Tools

> Status: proposta para aprovação. Referência técnica em [`ARCHITECTURE.md`](ARCHITECTURE.md).
> Cada fase termina com um executável utilizável e critérios de aceite verificáveis. Nenhuma fase depende de "reescrever depois": o MVP já nasce sobre o grafo, os tiles e o registro de operadores definitivos.

---

## Visão geral

| Fase | Nome | Entrega principal |
|---|---|---|
| **1** | **MVP: o motor vivo** | Canvas GPU com tiling, 1 pincel com pressão e papel procedural, grafo nos bastidores, Command Palette, Pie Menu, atalho com botão direito |
| 2 | Camadas não destrutivas | Pilha linear completa, ajustes e filtros com máscara, editor de nodes, arquivo `.atl`, export |
| 3 | Motor de pincéis via nodes | Brush Graph editável, curvas em tudo, ponteiras vivas, mixer + carimbo, histórico de carimbos |
| 4 | Canvas procedural | Canvas infinito, formatos SDF, biblioteca de superfícies, bordas e cantos procedurais |
| 5 | Ferramentas e ergonomia | Laço, Pen Tool vetorial, Liquify multi-camadas, seleções, workspaces, Pie Menus editáveis |
| 6 | Cor profissional | Roda triangular + Lab/OKLab, gestão de cor ICC, paletas |
| **7 (Final)** | **3D e Roda de Cores 3D** | Pintura em modelos 3D, Bridge com o Blender, visualizador de gama 3D |

---

## Fase 1: MVP, o motor vivo

**Objetivo:** provar os três pilares da arquitetura (tiles + LOD, grafo, operadores) num executável que já dá prazer de usar para rabiscar.

### Marcos

**1.1 Fundação**
- Workspace Cargo com os crates de `ARCHITECTURE.md` §3 (os ainda vazios ficam como esqueleto).
- `at-gpu`: inicialização `wgpu`, escolha de adaptador, pool de texturas e buffers, hot-reload de WGSL em modo debug.
- CI (GitHub Actions): build Windows/Linux/macOS, `clippy`, `rustfmt`, testes.

**1.2 Canvas com tiling**
- `at-tiles`: tiles esparsos 256², atlas na GPU, tabela de páginas, alocador por free-list, LRU.
- Mip pyramid incremental (redução 2×2 em compute shader só nos tiles sujos).
- `at-canvas`: câmera com pan, zoom (ao redor do cursor) e rotação; culling e seleção de LOD (§5.5); fallback para LOD mais grosso enquanto um tile não chega; composição em um único draw.
- Documento padrão configurável até 30.000 × 30.000.

**1.3 Grafo nos bastidores**
- `at-graph`: estrutura de dados (§4.1), validação de tipos, avaliação pull por tile com ROI e cache por hash.
- Nodes mínimos: `PaintLayer` (fonte), `Paper` (procedural), `Blend` (normal, multiply), `Output`.
- Execução interpretada (1 pass por node); a fusão de shaders fica para a Fase 2.
- Pilha linear mínima na UI (adicionar, remover, reordenar, ocultar camadas, opacidade) gerando comandos de grafo.
- Undo/redo de grafo e de pixels (copy-on-write por tile).

**1.4 Pincel com pressão e textura procedural**
- `at-input`: eventos de caneta com pressão (e inclinação quando disponível) em Windows e Linux no mínimo; macOS como meta.
- `at-brush`: gravação do traço (§6.1), espaçamento por distância, interpolação, buffer de traço por tile.
- 1 pincel redondo com: tamanho e opacidade por pressão (curva fixa no código, editável na Fase 3), dureza, e interação com o `height` do papel (grão).
- Pintura em LOD com refinamento em segundo plano (§5.6).
- Borracha como blend mode do mesmo pincel.
- 1 textura de papel procedural (ruído de fibra simples) visível no canvas e usada pelo pincel.

**1.5 Operadores, Command Palette, Pie Menu, atalhos**
- `at-ops`: registro de operadores, keymap em camadas salvo em RON.
- Todos os botões da UI do MVP são `OperatorButton`.
- Botão direito em qualquer botão → "Atribuir atalho…" com captura de tecla e aviso de conflito.
- Command Palette (`Ctrl+Space` / `F3`, remapeável) com busca fuzzy em operadores.
- 1 Pie Menu funcional (ex.: tecla `Q` alternando pincel, borracha, cor e tamanho) com seleção por direção.

**1.6 Polimento do MVP**
- Seletor de cor simples (HSB + sliders) para o pincel funcionar; a roda completa vem na Fase 6.
- Salvar e abrir num formato provisório (grafo RON + tiles zstd), e exportar PNG.
- Painel de diagnóstico: fps, tempo de GPU, VRAM usada, tiles residentes, fila de refinamento.

### Critérios de aceite da Fase 1
- [ ] Documento 20.000 × 20.000: pan e zoom a ≥ 60 fps (meta 120) em GPU de entrada recente.
- [ ] Pincel de 2.000 px afastado (zoom ≤ 10%) sem travamento perceptível; o refinamento em LOD 0 conclui em segundo plano.
- [ ] Pressão da caneta altera tamanho e opacidade em pelo menos Windows e Linux.
- [ ] O grão do papel aparece no traço.
- [ ] Reordenar, ocultar e mudar opacidade de camadas altera o grafo (verificável no painel de diagnóstico) e é desfazível.
- [ ] Qualquer botão da UI aceita um atalho novo via botão direito, e ele persiste após reiniciar.
- [ ] Command Palette encontra e executa todos os operadores do MVP.
- [ ] Pie Menu troca de ferramenta por direção do cursor.
- [ ] Benchmarks headless de pan/zoom e pincel rodando no CI.

---

## Fase 2: Camadas não destrutivas

- Pilha linear completa: grupos (Node Groups), blend modes completos, clipping, bloqueio de alfa.
- Ajustes não destrutivos com máscara própria: Curvas, Níveis, HSL, Balanço de cor, Mapa de gradiente.
- Filtros não destrutivos com máscara própria: Gaussian Blur (com atalho pela pirâmide de mips), Aberração Cromática, Nitidez, Ruído.
- **Editor de nodes** (workspace "Composição"): visualização e edição do mesmo grafo da pilha; item "Grafo" recolhível na pilha para estruturas não lineares (§4.5).
- Nodes de dados: `Split`/`Join` RGB + Alfa, `Math`, `Random(seed)`, `Drive` (campo controlando parâmetro), mapa de profundidade a partir de desfoque/luminância.
- Fusão de nodes pontuais em shader WGSL gerado (§4.4).
- Formato `.atl` definitivo com leitura sob demanda e salvamento incremental.
- Node `Export` em qualquer ponto do grafo (PNG, JPEG, TIFF, EXR).
- Importar imagens como camadas.

**Aceite:** pilha com 20 ajustes sobre 20k × 20k continua interativa; qualquer ajuste editável a qualquer momento sem rasterizar; abrir um `.atl` gigante mostra prévia em < 1 s.

## Fase 3: Motor de pincéis via nodes

- Brush Graph editável no editor de nodes (domínio `Brush`), compilado para WGSL por lote de dabs.
- `Curve` node em qualquer parâmetro; inputs: pressão, inclinação, twist, velocidade, direção, distância, tempo, aleatório.
- Ponteiras: procedural, imagem, **amostra do canvas**, e **ponteiras vivas** animadas por tempo/seed.
- `Paper Height` e `Canvas Sample` como inputs do pincel.
- **Mixer integrado** (`pickup`) em qualquer pincel; smudge combinável.
- Captura `Alt` (cor) e `Alt+X` (região) com **histórico de carimbos na paleta**.
- Biblioteca de pincéis, presets e import/export de pincéis.
- Estabilizador de traço configurável.

**Aceite:** um mesmo pincel reage visivelmente diferente em dois papéis; um carimbo capturado vira ponteira em um clique; editar uma curva atualiza o pincel sem recompilar shader.

## Fase 4: Canvas procedural

- Canvas infinito (sem bordas, com crescimento automático dos tiles).
- Formatos via SDF: círculo, oval, polígono, forma livre por caminho Bézier.
- Biblioteca de superfícies: tela de gesso, linho, algodão, papel de aquarela, papel para óleo, com parâmetros (escala, direção da fibra, rugosidade).
- Bordas e cantos procedurais: desgaste, lascas, rebarba, moldura, adaptados ao formato.
- Iluminação simples do relevo do papel na visualização (opcional, não afeta export).

**Aceite:** trocar o formato de retângulo para círculo faz as bordas desgastadas seguirem o círculo sem nenhuma ação extra; zoom de 1% a 3.200% sem perda de detalhe da textura.

## Fase 5: Ferramentas e ergonomia

- Laço livre e poligonal; seleção como `Field` (usável como máscara em qualquer lugar).
- **Pen Tool** vetorial precisa (Bézier com handles, edição de nós, conversão para seleção, traço com pincel ao longo do caminho).
- **Liquify multi-camadas**: deformação como campo de deslocamento aplicado a várias camadas ou grupos ao mesmo tempo, não destrutivo (node `Displace` alimentado pelo campo).
- Transformação (mover, escalar, rotacionar, distorcer) não destrutiva.
- **Workspaces** customizáveis (Pintura, Edição, Nodes, 3D) com painéis reorganizáveis e salvos.
- Editor de Pie Menus e de keymap com presets.
- Command Palette indexando nodes, filtros e configurações.

**Aceite:** Liquify em um grupo de 10 camadas é interativo e pode ser editado ou removido depois.

## Fase 6: Cor profissional

- Roda triangular como padrão, sliders HSB, CIELAB e OKLab.
- Gestão de cor ICC (documento e monitor) via `lcms2`; soft-proofing.
- Paletas, harmonias de cor e integração com o histórico de carimbos.

## Fase 7 (Final): 3D e Roda de Cores 3D

- **Roda de Cores 3D:** volume da gama do perfil ativo em Lab/OKLab, interativo, com fatias por matiz mostrando a quantidade real de variações perceptíveis.
- Importação de `.glb`, `.obj` (nativo) e `.fbx` (via conversão).
- Pintura *hand-painted* direta na malha por projeção, com camadas e ajustes não destrutivos nas texturas UV (domínio `Material`).
- **Bridge com o Blender:** add-on Python, envio de cena/modelo em 1 clique e atualização de texturas em tempo real nos dois sentidos.

**Aceite:** pintar num modelo no Art Tools e ver a textura atualizar no Blender em menos de 1 s.

---

## Fora do escopo por enquanto

Animação quadro a quadro, colaboração em tempo real, scripting público (a API de operadores já prepara o terreno) e versão web (o `wgpu` já prepara o terreno). Podem entrar depois da Fase 7.
