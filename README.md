<p align="center">
  <img src="imagens/icone.png" width="140" alt="Missão Live">
</p>

<h1 align="center">MLBlender</h1>

<p align="center">
  <b>Edge blending, mapeamento de projeção e painéis de LED.</b><br>
  Junte 2, 3 ou quantos projetores quiser numa imagem só, em parede reta ou curva, sem placa de vídeo especial.<br>
  Funciona com Holyrics, ProPresenter, OBS, vMix, Resolume e qualquer programa que mande a imagem para um monitor.
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ BAIXAR PARA WINDOWS</b></a> &nbsp;·&nbsp;
  <a href="https://livepix.gg/missaolive"><b>♥ APOIAR PELO LIVEPIX</b></a>
</p>

---

![MLBlender](imagens/tela-principal.png)

## O que ele faz

- **Edge blending:** emenda suave entre projetores, sem a faixa clara no meio. Ajuste de largura, curva, luminância e gama por cor.
- **Monitor virtual:** cria um monitor "largo" (ex.: 3840×1080) para o Holyrics/ProPresenter projetar, e o MLBlender divide entre os projetores. Sem Eyefinity, Surround ou Mosaic.
- **Assistente de configuração:** modelos prontos (2/3/4 projetores, grade 2×2, painel de LED, divisor DualHead2Go/TripleHead2Go) — calcula slices e blends automaticamente.
- **Prévia das saídas:** miniatura de cada projetor/tela na janela principal.
- **Correção de cantos (keystone)** para projetor torto ou de lado.
- **Malha (mesh warp)** para parede curva ou irregular, com atalho de **arco** para tela cilíndrica.
- **Nível de preto:** iguala o preto fora da emenda em cena escura.
- **Máscaras:** apaga porta, coluna, púlpito, ou recorta a projeção num formato. Polígono livre com borda suave.
- **Painéis de LED:** gabinetes, mapeamento pixel a pixel, rotação, espelho, gabinetes desligados (painel irregular) e cartão de teste com a posição X/Y de cada gabinete para a processadora (NovaLCT, LEDVISION…).
- **NDI e Spout:** recebe de OBS, vMix, Resolume ou outro PC, e envia cada saída pela rede.
- **Placa de captura:** recebe de placa de captura HDMI/SDI, captura USB ou câmera.
- **Alinhar com câmera:** uma webcam filma a parede e o programa acerta cantos, blend e malha sozinho.
- **Ao vivo:** tela preta com fade, congelar e cenas, com atalhos que funcionam com o Holyrics na frente.
- **Controle pelo celular:** pelo QR Code, no mesmo Wi-Fi.
- **Atualização automática:** avisa quando sai versão nova e atualiza com um clique.
- **Sem limite** de saídas, slices, projetores ou painéis. Qualquer placa de vídeo (NVIDIA, AMD, Intel).
- **Guia completo** dentro do programa (botão **? Guia** ou F1).

![Dois projetores com blend](imagens/blend.png)

![Parede curva com malha](imagens/parede-curva.png)

![Painéis de LED com gabinetes](imagens/led.png)

## Como instalar

1. Vá em **[Releases](../../releases/latest)** e baixe o arquivo `MLBlender-Setup-….exe`.
2. Execute. Se o Windows mostrar **"O Windows protegeu o computador"**, clique em **Mais informações → Executar assim mesmo** (o instalador não tem assinatura digital paga).
3. Abra o **MLBlender** pelo atalho da área de trabalho.

**Requisitos:** Windows 10 ou 11 (64 bits), placa de vídeo com DirectX 11. Para NDI, instale o NDI Tools/Runtime (gratuito, [ndi.video/tools](https://ndi.video/tools)).

## Começo rápido (2 projetores)

1. Ligue os projetores e deixe o Windows em **Estender** (`Win`+`P`).
2. **Ferramentas → Monitor virtual…** → crie o monitor com a resolução total. No Holyrics/ProPresenter, mande o telão para ele.
3. **Ferramentas → Assistente de configuração…** → modelo "2 projetores lado a lado", escolha o monitor de cada projetor.
4. **▶ Saídas ligadas** → ligue **Cartão de teste** e **Modo edição** e alinhe os cantos e o blend.
5. Desligue o cartão de teste. Pronto.

## Perguntas frequentes

**O instalador já instala tudo o que precisa?**
Sim. O programa vem completo: não precisa instalar .NET nem nada à parte. O driver do monitor virtual também vem junto e é instalado só quando você clica em **Ferramentas → Monitor virtual…** (o Windows pede permissão de administrador uma vez). A única coisa que não vem junto é o **NDI Runtime**, e ele só é necessário se você for usar NDI. É gratuito, em [ndi.video/tools](https://ndi.video/tools).

**Funciona sozinho, sem ProPresenter ou Resolume?**
Sim. O MLBlender faz a parte de blend e mapeamento que você teria nesses programas. Ele não toca vídeo nem mostra letra ou slide: ele pega uma imagem pronta e distribui entre os projetores e painéis. Então você usa junto com o programa que gera o conteúdo (Holyrics, PowerPoint, OBS, vMix, navegador, player de vídeo…). Para alinhar os projetores, ele tem o próprio cartão de teste.

**Funciona com o Holyrics?**
Sim, foi feito para isso:
1. O MLBlender cria um **monitor virtual** largo (ex.: 3840×1080 para dois projetores).
2. No Holyrics, mande o **telão** para esse monitor virtual.
3. O MLBlender captura esse monitor e divide entre os projetores reais, com o blend na emenda.

O Holyrics continua funcionando normalmente. Se ele estiver enviando NDI, também dá para receber por NDI, sem monitor virtual.

**O MLBlender precisa estar no mesmo computador do Holyrics?**
O ideal é sim: com o monitor virtual não há atraso, perda nem equipamento a mais. Se precisar de dois computadores, ligue a saída HDMI do PC do Holyrics numa **placa de captura** no PC do MLBlender e escolha *Fonte → Placa de captura / câmera*. Também dá por NDI, pela rede.

**Preciso de placa de vídeo especial (Eyefinity, Surround, Mosaic)?**
Não. Funciona com qualquer placa NVIDIA, AMD ou Intel que suporte DirectX 11. Basta o Windows enxergar os projetores como monitores (modo **Estender**).

**Quantos projetores ou painéis posso usar?**
Não há limite no programa: o limite é quantas saídas de vídeo o seu computador tem. Também dá para enviar saídas por NDI para outro computador.

## Apoie o projeto

O MLBlender é **gratuito**. Se ele ajudou no seu culto ou evento, apoie com qualquer valor:

### ♥ [livepix.gg/missaolive](https://livepix.gg/missaolive)

---

<sub>MLBlender · Missão Live. Uso gratuito; veja [LICENCA.md](LICENCA.md). NDI® é marca registrada da Vizrt NDI AB.</sub>
