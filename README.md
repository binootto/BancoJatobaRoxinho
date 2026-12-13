# Banco de Jatobá e Roxinho 3D (WebGL / Three.js + glTF 2.0)

Visualizador 3D interativo de estúdio com renderização fisicamente realista (**PBR — Physically Based Rendering**) e exportador integrado para **glTF 2.0 binário (`.glb`)** do **Banco de Jatobá e Roxinho sobre Rodízios**, desenvolvido em arquivo único (`single-file`) sem necessidade de etapas de build ou dependências locais.

## 📐 Especificações Técnicas e Dimensões Reais

O modelo 3D foi construído em escala real ($1\text{ unidade} = 1\text{ metro}$), centralizado nos eixos $X = 0$ e $Z = 0$, com a base das rodas apoiada exatamente em $Y = 0$:

| Característica | Medida / Detalhe |
| :--- | :--- |
| **Comprimento Total ($X$)** | $1,32\text{ m}$ |
| **Largura / Profundidade ($Z$)** | $1,00\text{ m}$ |
| **Altura Total ($Y$)** | $0,82\text{ m}$ (até o topo do encosto inclinado) |
| **Altura Livre dos Rodízios** | $0,078\text{ m}$ ($7,8\text{ cm}$ do piso até a base de Jatobá) |
| **Altura do Assento Estrutural** | $0,223\text{ m}$ ($22,3\text{ cm}$ do piso até o topo das ripas de Roxinho) |
| **Inclinação do Encosto** | $\approx 10^\circ$ ergonômico |

## 🏗️ Arquitetura Estrutural do Móvel

O grupo raiz exportável chamado `Banco_Jatoba_Roxinho` é organizado de forma hierárquica para facilitar a inspeção e edição em softwares externos (Blender, Unreal Engine, Unity, visualizadores CAD/Web):

1. **Estrutura da Base (`Estrutura_Madeira_Jatoba`):**
   * Laterais externas robustas em madeira maciça **Jatobá** ($14,5\text{ cm}$ de altura $\times$ $4,2\text{ cm}$ de espessura), travessas frontal e traseira, 3 longarinas internas de reforço do estrado e blocos de montagem dos rodízios.
2. **Assento Ripado (`Assento_Ripas_Roxinho`):**
   * **6 ripas largas espaçadas** em madeira nobre **Roxinho** (*Peltogyne* spp. / *Purpleheart*) com variação tonal natural entre as tábuas e **parafusos pretos aparentes** com arruela nas extremidades.
3. **Encosto Inclinado (`Encosto_Jatoba_e_Roxinho`):**
   * Quadro estrutural inclinado com montantes laterais, travessa superior e reforços traseiros em **Jatobá**, preenchendo o painel interno com **4 pranchas horizontais largas** em **Roxinho** e parafusos pretos aparentes nas bordas.
4. **Rodízios Industriais (`Rodizios_Aco_Preto_Rodas_Laranjas`):**
   * 4 conjuntos giratórios nos cantos inferiores compostos por chapa de fixação parafusada, garfo articulado em **aço preto fosco** e **rodas em poliuretano laranja vibrante** ($52\text{ mm}$ de diâmetro) com cubo central preto.
5. **Conjunto de Estofado Opcional (`Colchao_e_Estofado_Sob_Medida`):**
   * Dimensionado sob medida ($1,228\text{ m}$ de largura interna) para encaixe exato entre as laterais de Jatobá:
     * **Colchão de Assento ($13\text{ cm}$) e Almofadão de Encosto ($11,5\text{ cm}$):** Revestidos em **Acquablock Karsten Impermeável — Palmares Bege**, com vivo/debrum em linho bege fendi e costuras verticais em 3 gomos.
     * **2 Almofadas Lombares Decorativas:** Acabamento em tecido liso **verde-oliva/musgo suave**.

## 🎨 Texturas Procedurais PBR & Iluminação

Todas as texturas são sintetizadas dinamicamente via **HTML5 Canvas (`1024x1024`)** com espaço de cor `SRGBColorSpace` para manter a fidelidade cromática tanto no navegador quanto em visualizadores glTF externos:

* **Madeira Jatobá (`Madeira_Jatoba_Acetinada`):** Grãos longitudinais, porosidade e tonalidade castanho-âmbar avermelhada com mapas `map`, `roughnessMap` e `normalMap`.
* **Madeira Roxinho (`Madeira_Roxinho_Tom_A / B / C`):** Três variações tonais de púrpura/violeta profundo natural com veios orgânicos e relevo tangente.
* **Tecido Acquablock Karsten — Palmares Bege (`Acquablock_Karsten_Palmares_Bege`):** Trama sarja/lona impermeável em bege-areia estampada com folhagens botânicas tropicais (palmeiras, folhas leque e folhas largas) em verde-oliva, fendi, sândalo e terracota suave.
* **Estúdio Virtual & Pós-Processamento:** Iluminação HDRI procedural (`PMREMGenerator`) com softboxes simulados, sombras suaves (`PCFSoftShadowMap`), mapeamento de tons cinematográfico (`ACESFilmicToneMapping`) e *Bloom* sutil (`UnrealBloomPass`).

## 🎮 Funcionalidades Interativas

* **Exportação Direta `.GLB` (`Baixar Modelo (.GLB)`):** Utiliza o `GLTFExporter` oficial do Three.js para gerar e baixar o arquivo binário `banco-jatoba-roxinho.glb` contendo exclusivamente a geometria, hierarquia, materiais e texturas do banco (incluindo o estofado quando estiver ativo na cena).
* **Estofado Interativo (`Adicionar Estofado` / `Retirar Estofado`):** Adiciona ou remove o conjunto de colchão, almofadão de encosto e almofadas lombares com animação suave de encaixe (*drop-in*).
* **Animação de Apresentação (`Giro 360°`):** Rotaciona o banco continuamente em 360° enquanto as **4 rodas laranjas** giram e os garfos articulados oscilam em sincronia.
* **Ferramentas de Inspeção:**
  * **Cotas 3D:** Exibição/ocultação das linhas técnicas de dimensionamento ($1,32\text{ m} \times 1,00\text{ m} \times 0,82\text{ m}$).
  * **Raio-X (Wireframe):** Visualização da malha poligonal de todos os componentes.
* **Presets de Câmera:** Transições suaves entre as vistas *Isométrica*, *Frontal*, *Lateral*, *Superior* e *Detalhe Rodízio*.
* **100% Responsivo (Desktop & Mobile):** Interface adaptável com gestos nativos multi-touch (rotação com 1 dedo, zoom por pinça e pan com 2 dedos), ajuste automático de FOV em telas retrato e botão **Minimizar botões** no celular.

## 🚀 Como Executar Localmente ou Publicar

Como o projeto utiliza **ES Modules** e **Import Maps** apontando diretamente para o CDN oficial do `three@0.169.0`, não há necessidade de instalar pacotes via `npm`:

1. Salve o arquivo HTML como `index.html` (ou `banco_jatoba_roxinho_3d.html`).
2. Abra através de qualquer servidor HTTP local ou hospedagem estática (como **GitHub Pages**, **VS Code Live Server**, **Vercel** ou `npx serve`).
   > *Nota:* Evite abrir via protocolo `file://` diretamente no navegador, pois políticas de segurança CORS bloqueiam módulos ES6 locais.

## 🛠️ Tecnologias Utilizadas

* **Three.js (`v0.169.0`)** — Motor WebGL 3D
* **OrbitControls** — Navegação orbital e gestos touch
* **RoundedBoxGeometry** — Geometrias chanfradas de precisão
* **GLTFExporter** — Serialização binária glTF 2.0 (`.glb`)
* **EffectComposer / UnrealBloomPass / OutputPass** — Pipeline de pós-processamento gráfico
* **HTML5 Canvas 2D API** — Síntese procedural de mapas Albedo, Normal e Roughness