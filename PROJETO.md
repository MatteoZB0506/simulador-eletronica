# Bancada Eletrônica — Documento Mestre de Desenvolvimento

## 1. Visão Geral e Conceito
- **Título:** Bancada Eletrônica (MVP)
- **Gênero:** Simulador técnico e didático de diagnóstico e reparo de eletrônicos em 2D (vista superior da bancada), inspirado em *PC Building Simulator*, *Electrician Simulator* e *Papers, Please*, porém com investigação elétrica real (sem apenas clicar em peças destacadas em vermelho).
- **Objetivo Didático:** Ensinar eletrônica prática do zero por meio de casos progressivos, mostrando por que um componente queima e como diagnosticar falhas usando instrumentos reais de bancada.
- **Stack Técnica:** HTML5, CSS3 e JavaScript puro (sem engines pesadas), com Web Audio API para efeitos sonoros (bip do multímetro, estalo de fusível queimando, clique de ferramentas) e compatibilidade direta com GitHub Pages.

## 2. Mecânicas Principais Implementadas (MVP 1.0)
- **Caso 01 (Tutorial Guiado — Fonte Chaveada / Linear 12V DC Inoperante):**
  - **Desmontagem:** Uso de chave Philips para remover os 4 parafusos da tampa acrílica e expor a PCB (entrada AC 127V/220V -> Fusível F1 -> Ponte Retificadora -> Barramento 12V DC e GND -> Capacitor Eletrolítico C1 -> LED indicador de saída).
  - **Inspeção Visual:** Identificação de fusível rompido e capacitor eletrolítico estufado.
  - **Multímetro Digital Interativo:**
    - Pontas de prova Vermelha (+) e Preta (COM) posicionáveis nos pads dos componentes.
    - Modos: **Continuidade** (bip sonoro quando resistência < 50 Ω), **Resistência (Ω)** e **Tensão DC (V)**.
  - **Armadilha Realista de Bancada:** O fusível F1 abriu porque o capacitor C1 está em curto-circuito na linha de 12V com o GND. Se o jogador trocar apenas o fusível sem medir e substituir C1, ao clicar em "Testar na Tomada" o novo fusível queima imediatamente com efeito visual e sonoro de faísca.
  - **Retrabalho e Estoque:** Ferro de solda para remover peças defeituosas e estoque de componentes novos para soldar nos pads.
  - **Modo Tutorial Toggle:** Painel passo a passo no topo da tela explicando a lógica do diagnóstico (pode ser ativado ou desativado a qualquer momento).

## 3. Roadmap de Evolução (Próximas Etapas)
- **Etapa 01 (Concluída no MVP):** Bancada base 2D, desmontagem de parafusos, multímetro (continuidade, resistência, tensão), ferro de solda, troca de peças e Caso 01 (Fonte 12V com fusível aberto + capacitor em curto).
- **Etapa 02 (Concluída no MVP):** Painel de tutorial interativo guiado e documentação do projeto.
- **Etapa 03 (Concluída — Sistema de Oficina "BancadaOS" & Navegador Estilo Chrome):** Interface em estilo desktop Windows (`BancadaOS`, acessível pelo botão `💻 Computador`) com navegador multi-abas dinâmico estilo Google Chrome (`+` Nova Guia, `×` fechar aba, barra de URL, várias abas simultâneas de **DataLib Wiki**, **ElectroShop**, **CorreioTech** e **BancoTech**; clicar em `📄 Datasheet` na loja abre uma nova aba da Wiki). Tanto a **ElectroShop** (24 itens representativos das 8 categorias pai, incluindo `SMD` e itens `demo` das Etapas 04/05) quanto a **DataLib Wiki** (25 componentes com pinout SVG 2D + aba `🕒 Recentes`) seguem taxonomia em 3 níveis (`Categoria Pai` → `Subcategoria` → `Montagem PTH/SMD`). Inclui ainda fluxo de aceite de pedidos no **CorreioTech** antes de irem para **Ordens (OS)** (com sub-abas `🛠️ Em Andamento` e `✅ Finalizados`), **Lixeira** com restauração de e-mails antigos e SPAM, **Bloco de Notas (`notas.txt`)**, tudo persistido em `localStorage`.
- **Etapa 3.5 (Concluída — Realismo de Bancada, Erros Clássicos & Acabamento):**
  - **Entrega Manual & Lucro Líquido:** Botão "Entregar ao Cliente" com validação de placa limpa, desligada e tampa fechada, gerando relatório de Receita − Custo de Peças = Lucro Líquido.
  - **Extrato Financeiro:** Aba de extrato na Central da Oficina registrando todas as entradas e saídas.
  - **Solda Realista Pad por Pad, Solda Fria & Insumos:** Dessoldagem, limpeza com `🧻 Malha de Cobre`, solda de terminais com `🔥 Estanho+Ferro`, reflow de solda fria (`OS #006`) e reconstrução de pad arrancado (`🪢 Fio Jumper`) agora funcionam **individualmente pad por pad** (sem auto-troca do multímetro ao clicar em um pad). Pads soldados ficam **prata brilhante**, solda fria fica **opaca/esbranquiçada**, **Estanho** e **Malha de Cobre** são insumos consumíveis do ElectroShop, e há risco de **Ponte de Solda** ponderado pela distância real entre os pads.
  - **Cartão Laminado na Bancada (`🎨 Tabela de Cores`):** Tabela de referência de resistores de 4 faixas fixada diretamente sobre o tapete ESD da bancada (além do modal `📚 Datasheets & Cores`).
  - **Física Realista de Carga/Descarga em `C1`:** Quando `R1` e `LED1` estão funcionando, o LED drena a carga de `C1` ao desligar (podendo chegar com carga residual de `~4.5V` em 50% dos casos). Quando o caminho do LED está aberto/queimado (`OS #004`, `OS #007`), `C1` íntegro chega **100% carregado com 12V** e retém a carga após o teste, exigindo uso do **Descarregador 1kΩ** (que também atualiza o multímetro conectado na hora). Sempre que a placa é energizada com `F1`, `BR1` e `C1` funcionais, `C1` é recarregado para `12.0V`.
  - **Multímetro Genérico (Nó de Thévenin + Lei de Ohm):** `getNodeState()` e `measureOhmsLawCurrent()` calculam tensões de nó em `V DC` e corrente teórica em `A DC` (exibindo `mA`, como `+10.0 mA` no ramo do LED), além da armadilha de curto no modo Amperímetro (`FUSE ERR`, reposição por R$ 5,00).
  - **Soldagem Livre em Qualquer Slot:** Qualquer peça do estoque pode ser rotacionada de 90° em 90° e soldada em qualquer slot vazio (`state.slotPart` e `state.slotAngle`), renderizando o corpo e o tamanho originais da peça na PCB e simulando as consequências elétricas reais na bancada.
  - **Limpeza Localizada com Álcool Isopropílico & Fechamento Guiado:** Manchas de fluxo/eletrólito aparecem exatamente sobre cada componente soldado/danificado (`F1`, `BR1`, `C1`, `R1`, `LED1`). Energizar a placa sem limpar gera **45% de chance de curto por resíduo condutivo** (queimando `F1`). Ao recolocar a tampa acrílica, os 4 furos exibem anéis azuis pulsantes com contador `(X/4)` indicando os parafusos que faltam apertar.
  - **Variação de Defeitos na Fonte 12V (`BR1`, `R1`, `LED1`):** Além de `F1` e `C1`, agora a Ponte Retificadora `BR1`, o Resistor `R1 (1kΩ)` e o `LED1` são inspecionáveis, mensuráveis (com pad central `R1_LED`), dessoldáveis e vendáveis na Loja Virtual, alimentando as novas ordens `OS #004` e `OS #005`.
  - **UX da Bancada:** Botão "Soltar pontas" no multímetro e barra de resumo rápido da OS ativa.
- **Etapa 04 (Próxima — Novas Ferramentas de Bancada):**
  - **Fonte de Bancada Assimétrica (Injeção de Tensão + Visão Térmica):** Limitar corrente e injetar tensão em linhas em curto para fazer componentes SMD defeituosos aquecerem e ficarem visíveis no modo câmera térmica.
  - **Soprador Térmico (Estação de Ar Quente):** Para remoção e soldagem de CIs SMD.
  - **Osciloscópio:** Análise de ripple em fontes chaveadas, sinal PWM e clock de microcontroladores.
- **Etapa 05 (Campanha Progressiva de Placas):**
  - Caso 02: Controle de videogame / placa lógica com botão tátil oxidado e trilha rompida (reparo com jumper de fio).
  - Caso 03: Placa com curto invisível em capacitor cerâmico SMD (uso obrigatório da fonte de bancada + câmera térmica).
  - Caso 04: Regulador de tensão chaveado com ripple alto ou MOSFET em curto (uso do osciloscópio).

## 4. Regras de Fluxo de Trabalho para o Agente
- Sempre ler este arquivo `PROJETO.md` antes de implementar novas funcionalidades.
- Ao concluir qualquer etapa ou alteração solicitada, atualizar a seção "Roadmap de Evolução" neste arquivo marcando o que foi concluído e registrando decisões técnicas.
- Manter o código limpo, comentado em português e funcional para abertura direta no navegador (GitHub Pages).
- Sempre fazer `git add .`, `git commit` e `git push` para o repositório remoto ao finalizar uma tarefa aprovada.
