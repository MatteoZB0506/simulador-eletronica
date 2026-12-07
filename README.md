# ⚡ Bancada Eletrônica — Simulador de Reparos & Diagnóstico

Um simulador técnico e didático de eletrônica em 2D (vista superior da bancada), desenvolvido em HTML5, CSS3 e JavaScript puro com áudio sintetizado via Web Audio API.

## 🎯 Sobre o Jogo
Inspirado em *PC Building Simulator*, *Electrician Simulator* e *Papers, Please*, o **Bancada Eletrônica** coloca você no papel de um técnico de bancada que precisa investigar falhas elétricas reais usando instrumentos de medição — sem depender apenas de "peças destacadas em vermelho".

### ✨ Recursos Implementados (Até a Etapa 3.5)
- **Sistema de Oficina (`BancadaOS`):** Computador simulado estilo Windows com **CorreioTech** (e-mails de clientes `OS #001` a `OS #007` + SPAMs para jogar na Lixeira), **BancoTech** (extrato), **ElectroShop** (loja virtual), **Ordens (OS)**, **Bloco de Notas (`notas.txt`)** e **Lixeira**, salvos em `localStorage`.
- **Solda Realista, Solda Fria & Insumos:** Pads soldados ficam **prata**, solda fria/trincada aparece opaca (`OS #006` — basta refazer a solda!), **Estanho** e **Malha de Cobre** são insumos consumíveis da Loja Virtual, além de risco de **ponte de solda** e **pad arrancado** (`Fio Jumper`) e **Cartão de Código de Cores** na bancada.
- **Erros Clássicos & Realismo de Bancada:** Polaridade real em `C1`, `BR1` e `LED1` (com serigrafia desgastada em alguns casos), capacitor carregado quando não há LED para drenar (exigindo uso do **Descarregador 1kΩ**), queima do fusível do multímetro ao medir tensão no modo **Amperímetro (`A DC`)**, risco de curto por resíduo na placa, limpeza localizada com **Álcool Isopropílico** e fechamento guiado com os 4 parafusos antes da entrega.
- **Loja Virtual de Componentes:** Compre fusíveis e capacitores (avulsos ou em kits) usando o saldo da oficina para repor seu estoque.
- **Bancada 2D Vista Superior:** Tapete antiestático (ESD), placa de circuito impresso (PCB) detalhada, caixa de ferramentas e estoque de componentes.
- **Desmontagem Realista:** Use a Chave Philips para remover os parafusos da tampa acrílica e expor o circuito.
- **Multímetro Digital Interativo:**
  - Pontas de prova **Vermelha (+)** e **Preta (COM)** posicionáveis diretamente nos pads da placa.
  - Modos **Continuidade** (com bip sonoro abaixo de 50 Ω), **Resistência (Ω)** e **Tensão DC (V)**.
- **Retrabalho com Ferro de Solda:** Dessolde componentes queimados ou em curto e solde peças novas do estoque.
- **Simulação Física Realista:** Trocar apenas o fusível queimado sem eliminar o curto-circuito no capacitor faz o fusível novo abrir na hora ao ligar na tomada, com faísca visual e efeito sonoro!
- **Tutorial Interativo (Toggle):** Guia passo a passo no topo da tela explicando o porquê de cada medição e diagnóstico.

## 🕹️ Como Jogar
1. Abra o arquivo `index.html` diretamente em qualquer navegador moderno (ou acesse via GitHub Pages).
2. Selecione a **Chave Philips** e remova os 4 parafusos da tampa acrílica da Fonte 12V.
3. Use a **Lupa / Inspeção Visual** para observar o estado físico dos componentes (fusível rompido, capacitor estufado).
4. Selecione o **Multímetro**, escolha o modo (**Continuidade** ou **Resistência**) e clique nos pads dos componentes para posicionar as pontas **Vermelha** e **Preta**.
5. Use o **Ferro de Solda** para remover os componentes defeituosos (`F1` e `C1`).
6. Selecione os **componentes novos** no Estoque e clique nos pads vazios para soldá-los.
7. Clique em **"Testar na Tomada"** para energizar a fonte e confirmar o funcionamento (LED verde aceso e 12,0 V DC na saída!).

## 📁 Estrutura do Projeto
- `index.html` — Aplicação completa do MVP 1.0 (HTML5 + CSS3 + JS + Web Audio API).
- `PROJETO.md` — Documento mestre de arquitetura, mecânicas e roadmap de evolução.
- `README.md` — Visão geral pública do repositório.

## 🛠️ Tecnologias
- HTML5 / CSS3 / JavaScript (Vanilla ES6+)
- Web Audio API (síntese procedural de bip do multímetro, estalo de curto-circuito e cliques)
- Zero dependências externas — compatível diretamente com GitHub Pages.
