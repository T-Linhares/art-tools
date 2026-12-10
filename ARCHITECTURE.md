# Arquitetura do Art Tools

> Status: proposta para aprovação. Nenhum código foi escrito ainda.
> Este documento define a stack, a organização do código e os três núcleos técnicos do projeto: o **Node Graph** (compartilhado por camadas e pincéis), o **armazenamento em tiles com Viewport Tiling/Culling/Mipmapping** e o **modelo de traço gravado (stroke as data)**.

---

## 1. Princípios de engenharia

1. **GPU primeiro.** Pixels nunca são processados na CPU no caminho quente. A CPU orquestra (grafo, agendamento, I/O); a GPU calcula.
2. **Trabalho proporcional ao que se vê.** O custo de um frame depende da área visível na tela e do zoom, não do tamanho do documento.
3. **Tudo é um grafo.** Camadas, ajustes, máscaras, pincéis e o próprio canvas procedural são nodes. A pilha linear é só uma *vista* do grafo.
4. **Nada é destrutivo por padrão.** Pixels pintados são a única "fonte" rasterizada; todo o resto é recalculável. Até os traços são guardados como dados e podem ser re-renderizados.
5. **Toda ação é um Operador.** Botões, atalhos, Command Palette, Pie Menus e scripts chamam o mesmo registro de operadores. Isso é o que torna "botão direito em qualquer lugar → atalho" trivial.

---

## 2. Stack escolhida: Rust + `wgpu`

### Decisão

| Camada | Escolha | Observação |
|---|---|---|
| Linguagem | **Rust** (edition 2024) | Segurança de memória sem GC, concorrência sem data races |
| GPU | **`wgpu`** (série 30.x na data deste documento) | Vulkan, Metal, DX12 e WebGPU a partir de um único código |
| Shaders | **WGSL**, com geração de código para nodes fundidos | Compilado em runtime via `naga` |
| Janela e entrada | **`winit`** + camada própria de tablet | Ver seção 9 |
| UI | **`egui`** renderizado pelo próprio `wgpu`, atrás de uma camada de abstração (`at-ui`) | Pode ser trocado depois sem tocar no core |
| Serialização | `serde` + RON (grafo, preferências) e contêiner binário próprio (pixels) | Ver seção 10 |
| Compressão de tiles | `lz4_flex` (RAM, rápido) e `zstd` (disco) | |
| Paralelismo CPU | `rayon` + threads dedicadas para I/O | |

### Por que Rust + wgpu e não C++ + Vulkan

- **Portabilidade real com um só backend de código.** Com C++ teríamos que manter Vulkan (Windows/Linux) e Metal (macOS) ou depender de MoltenVK. O `wgpu` traduz para a API nativa de cada sistema, e o mesmo código ainda roda no navegador via WebGPU, o que abre a porta para uma versão web no futuro.
- **Concorrência segura.** O motor vai ter threads de avaliação de grafo, de compressão de tiles, de I/O e de entrada da caneta rodando ao mesmo tempo. O borrow checker elimina uma classe inteira de bugs (data races, use-after-free) que em C++ só aparecem como travamentos aleatórios em arquivos grandes.
- **Ecossistema de projeto open-source.** `cargo` torna o build trivial para contribuidores, em vez de CMake + dependências de sistema.
- **Custo aceito.** O `wgpu` não expõe tudo do Vulkan (ex.: sparse binding nativo, alguns recursos de bindless). Contornamos com **virtual texturing em software** (seção 5), que é mais portátil de qualquer forma. Se um dia for necessário, o `wgpu` permite acessar a API nativa por baixo (`as_hal`) em pontos isolados.

### Por que `egui` e com uma camada de abstração

A UI precisa de: painéis reorganizáveis, workspaces, Pie Menus, Command Palette e menus de contexto em qualquer widget. O `egui` entrega isso rápido, desenha via `wgpu` (sem segundo contexto gráfico) e é imediato, o que combina com uma UI gerada a partir do registro de operadores. Ele fica atrás de `at-ui`, que expõe primitivas nossas (`Panel`, `OperatorButton`, `PieMenu`). Se no futuro quisermos uma UI totalmente customizada (ex.: renderizada em SDF pelo nosso próprio pipeline), só `at-ui` muda.

---

## 3. Organização do código (workspace Cargo)

```
art-tools/
├── crates/
│   ├── at-core/      # Tipos base: IDs, math (glam), cores, Rect, erros
│   ├── at-gpu/       # Contexto wgpu, pools de recursos, cache de pipelines, codegen WGSL
│   ├── at-tiles/     # Armazenamento esparso em tiles, atlas GPU, mip pyramid, residência
│   ├── at-graph/     # Node Graph genérico: tipos, validação, avaliação, cache, undo
│   ├── at-nodes/     # Biblioteca de nodes (imagem, máscara, matemática, procedurais)
│   ├── at-brush/     # Motor de pincéis: stroke recorder, brush graph, rasterização de dabs
│   ├── at-canvas/    # Viewport, câmera, culling, composição final na tela
│   ├── at-doc/       # Documento, pilha linear <-> grafo, histórico, formato de arquivo
│   ├── at-ops/       # Registro de Operadores, keymap, Command Palette, Pie Menus (lógica)
│   ├── at-input/     # Normalização de mouse, teclado e caneta (pressão, inclinação, velocidade)
│   ├── at-ui/        # Shell de interface (egui), workspaces, painéis
│   └── at-app/       # Binário: junta tudo, loop principal
├── shaders/          # WGSL reutilizável (blend modes, noise, filtros)
└── docs/
```

Regra de dependência: `at-core` ← `at-gpu` ← `at-tiles` ← `at-graph` ← (`at-nodes`, `at-brush`) ← `at-canvas` ← `at-doc` ← `at-ui` ← `at-app`. O `at-ops` depende só de `at-core`, e qualquer crate pode registrar operadores nele. Nenhum crate de core conhece `egui`.

---

## 4. Node Graph (núcleo compartilhado por Camadas e Pincéis)

O mesmo motor de grafo serve a três **domínios**: composição (camadas), pincel (por dab) e, no futuro, material 3D. O que muda entre domínios é o conjunto de nodes permitidos e o "contexto de avaliação".

### 4.1 Estrutura de dados

```rust
// IDs estáveis (não índices de Vec): sobrevivem a undo, copiar/colar e merge de arquivos.
pub struct NodeId(Uuid);      // gerados com v7 para ordenação temporal
pub struct SocketId { node: NodeId, slot: u16 }

pub struct Graph {
    pub domain: Domain,                       // Composite | Brush | Material
    pub nodes: SlotMap<NodeKey, Node>,        // armazenamento denso
    pub ids:   HashMap<NodeId, NodeKey>,
    pub links: Vec<Link>,                     // from: SocketId(out) -> to: SocketId(in)
    pub interface: GroupInterface,            // entradas/saídas expostas quando o grafo é um Node Group
    pub revision: u64,                        // incrementa a cada edição estrutural
}

pub struct Node {
    pub id: NodeId,
    pub kind: NodeKind,                       // referência a uma NodeDef registrada
    pub params: ParamBlock,                   // valores dos inputs não conectados
    pub ui: NodeUiState,                      // posição, recolhido, cor (ignorado na avaliação)
    pub bypass: bool,
}

pub enum NodeKind {
    Builtin(&'static NodeDef),
    Group(Arc<Graph>),                        // Node Group: um grafo dentro de um node
}

pub struct NodeDef {
    pub name: &'static str,                   // também indexado pela Command Palette
    pub inputs: &'static [SocketDef],
    pub outputs: &'static [SocketDef],
    pub domains: DomainMask,
    pub eval: EvalKind,                       // Pointwise(WGSL) | Neighborhood | Custom
    pub roi: fn(&ParamBlock, Rect) -> Rect,   // qual área de entrada é necessária para uma área de saída
}
```

### 4.2 Tipos de socket

| Tipo | Representação | Exemplo |
|---|---|---|
| `Image` | RGBA linear pré-multiplicado, f16, em tiles | Camada pintada, resultado de blur |
| `Field` | Escalar 1 canal em tiles (f16) | Alfa, máscara, mapa de profundidade |
| `Float`, `Vec2`, `Color` | Uniform | Raio do blur, cor |
| `Curve` | LUT 1D de 256 amostras (textura) | Curvas de ajuste e de pincel |
| `Seed` | u64 | Randomização determinística |
| `Stroke` | Lista de amostras de entrada (seção 6) | Traços gravados |

Conversões implícitas seguras são inseridas automaticamente (`Float → Field` constante, `Image → Field` via luminância ou alfa, à escolha). Separar RGB e Alfa é um node `Split` (`Image → Image(RGB, alfa=1) + Field`) e o inverso é `Join`. Como `Field` é um tipo de primeira classe, um mapa de profundidade, um ruído ou uma máscara pintada podem controlar **qualquer** parâmetro `Float` através de um node `Sample`/`Drive`, inclusive lá no fim da cadeia (roteamento não linear).

### 4.3 Avaliação: pull por tile, com ROI

A avaliação é **preguiçosa e dirigida pela demanda**, no estilo de compositores de cinema, e não "camada por camada no documento inteiro":

1. O viewport pede ao node `Output` os tiles visíveis no nível de detalhe (LOD) atual.
2. Cada node traduz a área pedida para a área que precisa das suas entradas usando `roi()`. Um ajuste de cor pede a mesma área; um blur de raio `r` pede a área expandida em `r / 2^lod`.
3. A recursão desce até as fontes (camadas pintadas, procedurais), que entregam só os tiles pedidos.
4. Resultados intermediários entram num **cache de tiles** com chave `(node, lod, tile, hash_de_conteúdo)`. O hash combina os parâmetros do node com os hashes das entradas, então editar um node invalida só o que está a jusante dele.

### 4.4 Compilação para GPU

O grafo não é interpretado node a node na GPU. Antes de avaliar, ele é **compilado** num plano de execução:

- **Fusão de nodes pontuais.** Cadeias de nodes `Pointwise` (curvas, níveis, HSL, blend modes, matemática, split/join) viram **um único shader WGSL gerado** que lê e escreve cada tile uma vez. Uma pilha com 10 ajustes custa praticamente o mesmo que 1.
- **Nodes de vizinhança** (blur, aberração cromática, liquify) quebram a fusão e rodam como passes de compute próprios, com borda (apron) lida dos tiles vizinhos.
- Shaders gerados são cacheados por hash da estrutura do subgrafo, não pelos valores; mudar um slider não recompila nada, só atualiza um uniform.
- Blur grande em LOD alto usa a pirâmide de mipmaps (blur de raio 200 px em LOD 3 é um blur de 25 px), o que mantém filtros pesados interativos mesmo afastado.

### 4.5 Pilha linear como projeção do grafo

A pilha de camadas que o usuário vê é gerada a partir do grafo, não o contrário:

- Uma camada é o padrão `Fonte → [Ajustes com máscara] → Blend(sobre o resultado de baixo)`. Um grupo é um Node Group com o mesmo padrão interno.
- Editar na pilha (mover, ocultar, mudar blend, adicionar ajuste) gera **comandos de edição do grafo**. O histórico de undo só conhece comandos de grafo.
- Se o usuário montar no editor de nodes algo que não cabe numa pilha (ex.: uma camada que alimenta duas saídas), a pilha mostra aquele trecho como um item **"Grafo"** recolhível, em vez de esconder ou destruir a estrutura. Os dois modos ficam sempre válidos.
- Cada ajuste/filtro tem um socket `mask: Field` opcional. "Máscara individual por filtro" é só ligar uma camada de máscara pintada nesse socket.

### 4.6 Histórico (undo)

- Edições de grafo: comandos reversíveis (`AddNode`, `Connect`, `SetParam`...), agrupáveis.
- Pixels: **copy-on-write por tile**. Antes de um traço modificar um tile, guardamos a referência ao tile antigo (não uma cópia: os tiles são imutáveis e compartilhados via `Arc`). Desfazer é trocar ponteiros. Tiles antigos vão para RAM comprimida e depois para disco conforme o histórico envelhece.

---

## 5. Armazenamento de pixels e Viewport Tiling / Culling / Mipmapping

### 5.1 Problema

Um documento de 20.000 × 20.000 px em RGBA f16 ocupa **3,2 GB por camada**. Com 30.000 × 30.000 são 7,2 GB. Não cabe em VRAM, e processar isso a cada pincelada é impossível em tempo real. A solução tem três partes: armazenar de forma esparsa, manter uma pirâmide de resolução e só processar o que a tela mostra.

### 5.2 Tiles esparsos

- Cada camada rasterizada é um mapa esparso `HashMap<TileCoord, TileRef>` com tiles de **256 × 256 px**. `TileCoord = (lod, x, y)` com `i32`, o que dá suporte natural a **canvas infinito** (coordenadas negativas incluídas).
- Tile ausente = transparente. Um canvas 20k × 20k com uma figura no centro ocupa só os tiles pintados.
- Tiles uniformes (uma cor sólida) são guardados como uma constante, sem pixels.

### 5.3 Pirâmide de mipmaps por camada

- Para cada LOD `k`, um tile cobre `256 × 2^k` px do documento. LOD 0 é a resolução real.
- Ao terminar de modificar um tile em LOD 0, ele é marcado sujo e um compute shader reduz 2×2 → 1 subindo a pirâmide (só a cadeia de pais daquele tile, não a imagem toda).
- Redução feita em espaço linear pré-multiplicado, evitando halos escuros nas bordas.

### 5.4 Residência na GPU (virtual texturing em software)

```
VRAM:  Atlas de páginas  = texture_2d_array<rgba16float>, 2048×2048 por camada do array
                           (64 slots de tile por camada do array, alocador por free-list)
       Tabela de páginas = buffer storage: TileCoord -> slot (hash aberto na GPU)
RAM:   Tiles frios comprimidos com lz4
Disco: Arquivo de swap com zstd para documentos gigantes ou histórico antigo
```

- Os shaders amostram camadas via tabela de páginas, então uma camada nunca precisa estar inteira na VRAM.
- Política de residência: LRU com prioridade. Tiles visíveis no LOD atual têm prioridade máxima; vizinhos fora da tela e o LOD seguinte (para zoom) são pré-carregados.
- Orçamento de VRAM configurável (padrão: 50% da memória da placa), com indicador na UI.

### 5.5 Algoritmo de Viewport Culling + seleção de LOD

Executado a cada frame em que a câmera ou o conteúdo mudam:

```
entrada: câmera (translação, zoom z, rotação θ), tamanho da janela, DPI
1. Calcular o retângulo visível em coordenadas do documento:
     transformar os 4 cantos da janela pela inversa da câmera
     → AABB (rotação gera AABB maior; ok, custo pequeno)
2. Escolher o LOD:
     lod = clamp(floor(log2(1 / (z * dpi_scale)) + bias), 0, lod_max)
     bias = 0 parado; bias = +1 durante pan/zoom rápido ou traço pesado (degradação controlada)
3. Listar tiles: para cada (x, y) cobrindo o AABB em LOD lod (+ 1 tile de margem)
     se o tile não intersecta a forma do canvas (SDF, seção 7) → descartar (culling de forma)
4. Para cada tile: se em cache e hash válido → usar; senão → pedir ao grafo (seção 4.3)
5. Enquanto um tile não chega: desenhar o tile do LOD mais grosso disponível,
     ampliado (nunca um buraco na tela, nunca um frame bloqueado)
6. Compor na tela com um único draw (quad em tela cheia amostrando o atlas do resultado),
     com filtragem trilinear entre LODs para não "estalar" no zoom
```

Os pedidos ao grafo entram numa fila com orçamento de tempo por frame (ex.: 6 ms de GPU a 120 Hz). O que não couber fica para o próximo frame. Resultado: a taxa de quadros nunca depende do tamanho do arquivo, só da resolução da tela.

### 5.6 Pintura em LOD (pincéis gigantes sem travamento)

É aqui que o requisito "pincel gigante em 30k × 30k sem travar" é atendido de verdade:

1. Enquanto o usuário pinta afastado, o traço é rasterizado **no LOD de visualização** (ex.: LOD 3, 64× menos pixels). O retorno visual é imediato.
2. Como o traço está gravado como dados (seção 6), uma **tarefa de refinamento** em segundo plano re-renderiza o mesmo traço em LOD 0 nos tiles afetados, em fatias que respeitam o orçamento de frame.
3. Quando o refinamento de um tile termina, a pirâmide daquele tile é recalculada a partir do LOD 0, e a prévia de baixa resolução é descartada.
4. Se o usuário der zoom antes do refinamento terminar, os tiles visíveis passam para o topo da fila.

A "leve depreciação temporária de visualização enquanto afastado" é exatamente o intervalo entre os passos 1 e 3, normalmente imperceptível.

---

## 6. Motor de pincéis

### 6.1 Traço como dados (stroke as data)

Toda entrada de caneta é gravada como uma sequência de amostras:

```rust
pub struct InputSample {
    pub t: f64,          // tempo em segundos desde o início do traço
    pub pos: DVec2,      // posição no documento (f64: canvas infinito sem perda de precisão)
    pub pressure: f32,
    pub tilt: Vec2,      // inclinação x/y
    pub twist: f32,      // rotação do corpo da caneta, quando o hardware fornece
    pub buttons: u8,
}
pub struct Stroke { pub brush: BrushRef, pub seed: u64, pub samples: Vec<InputSample> }
```

Velocidade, aceleração, direção e distância acumulada são **derivadas** das amostras, não gravadas. Com o `seed` fixo, rasterizar um traço é **determinístico**: é isso que permite pintura em LOD com refinamento (5.6), undo barato e, no futuro, trocar o pincel de um traço já feito.

### 6.2 Brush Graph

Um pincel é um grafo no domínio `Brush`, avaliado **por dab** (cada carimbo ao longo do traço):

```
[Pen Input] ─ pressure ─▶ [Curve] ─▶ size
            ─ tilt ─────▶ [Math: atan2] ─▶ angle
            ─ speed ────▶ [Curve] ─▶ [Mix ◀ Random(seed)] ─▶ opacity
[Tip: Procedural ellipse | Image | Canvas Sample | Animated] ─▶ shape
[Paper Height (canvas)] ─▶ [Curve] ─▶ grain
                                        ▼
                                  [Dab Output]
```

- Todo parâmetro numérico pode passar por um `Curve` node (LUT 1D editável).
- A parte numérica do grafo (por dab) é compilada para WGSL e roda num compute shader sobre **lotes de dabs**. A forma da ponteira é avaliada por pixel no shader de rasterização do dab.
- **Ponteiras vivas:** a ponteira é um subgrafo que recebe `time`, `dab_index` e `seed`, então pode ser animada, ruidosa ou gerada por matemática em tempo real.
- **Comunicação com o canvas:** o node `Canvas Sample` lê a imagem composta (ou uma camada específica) sob o dab, e `Paper Height` lê o relevo da textura procedural (seção 7). Um mesmo pincel reage diferente em linho ou em papel de aquarela sem nenhuma configuração extra.

### 6.3 Mixer + Carimbo integrados

- Cada dab tem um estado de "tinta carregada" (cor + uma pequena textura de amostra). O parâmetro `pickup` (0 = pincel normal, 1 = borrar total) mistura a tinta carregada com o que está sob o dab. Mixer e pincel comum são o mesmo pincel com `pickup` diferente, e o `pickup` pode vir de pressão, velocidade ou qualquer node.
- `Alt` captura cor; `Alt+X` (remapeável) captura uma **região** da pintura. A captura vira um `Swatch { kind: Color | Patch(TileRef) }` guardado no histórico de cores e pode ser usado como ponteira (`Tip: Image`).
- A borracha é um blend mode (`Erase`) do mesmo motor, não uma ferramenta separada.

### 6.4 Rasterização

- Dabs são rasterizados num **buffer de traço** separado (por tile, em LOD de trabalho) e só compostos na camada ao final do traço. Isso dá opacidade de traço correta (sem acúmulo nas sobreposições) e prévia barata.
- Espaçamento adaptativo por distância percorrida, com interpolação Catmull-Rom entre amostras para curvas suaves em movimentos rápidos.

---

## 7. Canvas procedural

- **Forma do canvas como SDF.** O formato (retângulo, círculo, oval, polígono, caminho Bézier livre ou infinito) é uma função de distância assinada `d(p)`. Ela serve para: recortar a composição, descartar tiles fora da forma (culling) e alimentar as bordas.
- **Texturas de superfície** (tela, linho, algodão, papel de aquarela, papel para óleo) são nodes procedurais em WGSL avaliados em **coordenadas do documento**, combinando ruído celular (Worley), ruído de Gabor para fibras orientadas e domain warping. Por serem funções contínuas, são infinitas e têm detalhe em qualquer zoom. Cada textura produz `albedo` e `height`; o `height` vira o input `Paper Height` dos pincéis.
- **Bordas e cantos** usam `d(p)` mais ruído: desgaste, lascas, rebarba de papel e moldura são funções de "distância até a borda", então **acompanham qualquer formato automaticamente** (círculo, oval ou forma livre). Cantos são detectados pela curvatura da SDF.
- Custo: só é avaliado nos tiles visíveis e cacheado como qualquer outro node.

---

## 8. Operadores, atalhos, Command Palette e Pie Menus

```rust
pub struct OperatorDef {
    pub id: &'static str,             // "brush.size_increase", "layer.new", "filter.gaussian_blur"
    pub label: &'static str,
    pub keywords: &'static [&'static str],   // sinônimos para a busca ("desfoque", "blur")
    pub context: ContextMask,         // onde está disponível (canvas, editor de nodes, ...)
    pub poll: fn(&AppState) -> bool,  // está habilitado agora?
    pub exec: fn(&mut AppState, &OpArgs) -> OpResult,
}
```

- **Tudo que a UI faz é um operador.** Botões de UI são `OperatorButton(op_id)`, então o menu de contexto (botão direito) de qualquer botão sabe qual operador ele dispara e oferece **"Atribuir atalho…"**, que captura a próxima combinação de teclas e grava no keymap.
- **Keymap** em camadas (padrão → preset → usuário), com detecção de conflito por contexto, salvo em RON legível.
- **Command Palette**: índice com busca fuzzy (`nucleo`) sobre operadores, nodes, filtros e configurações, ordenado por relevância + frequência de uso recente.
- **Pie Menu**: uma lista de até 8 operadores associada a uma tecla. Segurar a tecla abre o menu centrado no cursor; a seleção é pela **direção** (setor angular), com zona morta central. Soltar a tecla executa. Toque rápido (sem mover) mantém o menu aberto para clique. Pie Menus também são dados no keymap, editáveis pelo usuário.

---

## 9. Entrada (caneta, mouse, teclado)

- `winit` cuida de janela, teclado e mouse. O suporte a pressão/inclinação no `winit` ainda está chegando na série 0.31, então `at-input` define uma interface própria (`PenEvent`) com backends por plataforma: Windows Ink e WinTab no Windows, XInput2/libinput no Linux (X11 e Wayland `tablet-v2`), `NSEvent` no macOS. Avaliaremos o crate `octotablet` como base antes de escrever os nossos.
- Eventos de caneta são lidos numa thread própria com timestamp de hardware e entregues ao motor de pincéis sem esperar o frame de renderização (latência mínima). Eventos coalescidos são todos usados, não só o último.
- Mouse sem pressão usa velocidade como pressão sintética (configurável).

---

## 10. Formato de arquivo (`.atl`)

- Contêiner com seções: cabeçalho, grafo (RON), tiles de cada camada em LOD 0 (zstd, com índice para leitura sob demanda), mipmaps opcionais (abrir arquivos gigantes mostra a prévia instantaneamente) e, opcionalmente, os traços gravados.
- Leitura e escrita incrementais: salvar reescreve só os tiles alterados.
- Exportação (PNG, JPEG, TIFF, EXR) é feita por um node `Export` ligado a qualquer ponto do grafo, então dá para exportar canais ou ramos específicos.

---

## 11. Cores

- **Espaço de trabalho:** RGB linear, pré-multiplicado, f16. Blend modes e filtros operam nesse espaço.
- **Picker:** roda triangular (HSB) + sliders CIELAB e OKLab. O OKLab é usado para gradientes e interpolação de cores por ser perceptualmente uniforme.
- **Roda de cores 3D:** o volume da gama do perfil ativo (sRGB, Display P3...) é convertido para Lab e renderizado como malha 3D interativa. Fatias por matiz mostram que algumas matizes têm muito mais variações perceptíveis que outras.
- **Gestão de cor** (perfis ICC do monitor e do documento) via `lcms2` numa fase posterior; a arquitetura já separa o espaço de trabalho do espaço de exibição.

---

## 12. 3D e Bridge com o Blender (preparação)

- O domínio `Material` do grafo e o armazenamento em tiles já servem para texturas em espaço UV: uma textura de modelo 3D é só mais uma "camada" com coordenadas UV.
- Pintura em 3D por **projeção**: o pincel rasteriza em espaço de tela, e um pass de GPU reprojeta para os texels UV visíveis (com teste de profundidade), o que evita costuras de UV.
- Importação via `gltf` (`.glb`) e `.obj` nativos; `.fbx` via conversão.
- Bridge: um add-on Python do Blender conversa com o Art Tools por socket local (protocolo simples em mensagens binárias). Malhas trafegam em glTF; texturas são trocadas por arquivo compartilhado ou memória compartilhada para atualização em tempo real.

---

## 13. Orçamentos de performance (metas verificáveis)

| Métrica | Meta |
|---|---|
| Pan/zoom em documento 20k × 20k | 120 fps estáveis numa GPU de entrada recente |
| Latência caneta → pixel na tela | ≤ 1 frame + tempo do compositor do sistema |
| Pincel de 2.000 px de diâmetro afastado | Sem queda abaixo de 60 fps |
| Abrir arquivo 20k × 20k | Prévia em < 1 s (mipmaps salvos), carga completa sob demanda |
| VRAM | Respeita o orçamento configurado em qualquer tamanho de documento |

Benchmarks automáticos (headless, via `wgpu`) entram no CI a partir da Fase 1 para impedir regressões.

---

## 14. Riscos e decisões em aberto

| Risco | Mitigação |
|---|---|
| Suporte a caneta imaturo no ecossistema Rust | Camada `at-input` própria com backends por plataforma; validar cedo na Fase 1 |
| Codegen WGSL do grafo ficar complexo | Começar com interpretação (1 pass por node) e ligar a fusão quando o grafo de camadas estabilizar |
| `egui` limitar a UI | Isolado em `at-ui`; troca possível sem afetar o core |
| Determinismo do traço entre GPUs diferentes | Pequenas diferenças de float são aceitáveis no refinamento; o arquivo guarda os pixels de LOD 0 como verdade, os traços são opcionais |
