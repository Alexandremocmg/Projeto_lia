# Lia • Luz de volta

Protótipo de atuação facial para uma cena de 15 s a 24 fps. A personagem é um busto original modelado em código. O cenário é um fundo procedural com paralaxe, luzes desfocadas e partículas. A câmera se aproxima em arco, recua na fala mais longa e volta ao rosto.

## Assistir e explorar

O vídeo final fica em `out/lia.mp4`. O pacote da VPS contém o projeto, a voz e o GLB. A pasta de saídas é criada na primeira execução. Para inspecionar a personagem no navegador, rode `node tools/server.mjs` na raiz e abra [a cena local](http://127.0.0.1:4173). O servidor escuta apenas em loopback. Use o controle de tempo para examinar a atuação. O seletor fixa uma expressão, com a fala desativada no rosto. Selecione Cena para restaurar a atuação completa.

## Preparar a VPS

Use Linux, Node.js 20 ou mais recente com npm, FFmpeg com libx264 e AAC, ffprobe e as bibliotecas de sistema do Chromium. Extraia o pacote em uma pasta separada. Instale as dependências do navegador com a conta de administração da VPS se necessário. A instalação inicial exige acesso aos repositórios de pacotes. A cena não precisa de rede externa para renderizar.

```sh
npm install
npx playwright install --with-deps chromium
npm test
sh tools/vps.sh
```

A opção `sh tools/vps.sh --1080` renderiza em 1920 × 1080. Guarde a saída anterior se desejar preservar as duas versões. O teste registra o ambiente em `out/host.txt`, cada quadro e as medições em `out/metrics.json`, os fluxos em `out/streams.json` e uma folha de revisão em `out/revisao.jpg`. O primeiro teste deve ser em 720p. Confirme o nome do renderizador no relatório. Se o WebGL 2 falhar, o processo deve parar. A velocidade da máquina só altera o tempo de produção.

O modo padrão envia PNGs pelo pipe do FFmpeg, com controle de fluxo, e grava H.264 yuv420p e AAC no MP4. O script confere contagem, cadência e duração, e tenta decodificar o arquivo inteiro. Avalie também pálpebras, olhar, articulação e ritmo assistindo ao vídeo com áudio.

## Windows e exportação local

O modo alternativo `node tools/render.mjs --webcodecs` usa Chrome com WebCodecs H.264/AAC e grava o contêiner por meio de `tools/mp4.mjs`. O modo requer suporte a esses codecs e a Uint8Array.toBase64. O modo `--resume` usa o arquivo de progresso local se existir. Use somente para retomar uma interrupção com a mesma cena, dimensões e versão do navegador. Para alterações de conteúdo execute sem `--resume`. O renderizador local usa Chrome instalado no Windows e o Chromium do Playwright no Linux. O pacote inclui os módulos de Three.js usados na cena e sua licença. Instale o Playwright para automação ou use o que acompanha o ambiente local do Codex.

No Windows a medição opcional de memória soma os conjuntos de trabalho dos processos consultados com o auxiliar abaixo. O Linux usa /proc. A soma pode contar páginas compartilhadas mais de uma vez. A amostragem pode perder picos entre medições. A métrica browserCpuSec é o tempo de CPU acumulado dos processos ativos do navegador no instante da coleta.

```powershell
& C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe /nologo /out:tools\Memory.exe tools\Memory.cs
node tools/render.mjs --webcodecs
node tools/verify.mjs
node tools/contact.mjs
```

A verificação no Chrome reproduz o arquivo até o fim, mede quadros, decodifica a trilha e compara sua energia com a do WAV a cada 10 ms. A folha `out/expressoes.jpg` é extraída do vídeo.

## Modelo, áudio e atuação

| Arquivo | Função |
| --- | --- |
| src/model.js, face.js, sculpt.js | Modelagem, skin do pescoço, morfos, peças da roupa e encaixes |
| tools/model.mjs | Gera assets/lia.glb com GLTFExporter |
| src/character.js | Carrega o GLB e localiza os controles |
| src/sequence.js | Poses, tempos de transição, piscadas e direção do olhar |
| src/expressions.js | Pesos dos morfos, movimento e recorte das íris pelas pálpebras |
| src/body.js | Pescoço, tórax, cabeça, respiração e balanço dos brincos |
| src/lips.js | Envelope de energia com antecipação de 20 ms e suavização |
| src/camera.js, light.js | Trajetória de câmera, luzes, ambiente e vaga-lume |
| src/view.js | Cena Three.js, controles e avaliação em tempo absoluto |
| tools/session.mjs, render.mjs | Playwright, SwiftShader, captura, métricas e envio para codificação |

O modelo pronto está em `assets/lia.glb`. Para alterá-lo edite a geometria e execute `node tools/model.mjs` e os testes. A pele do pescoço usa três juntas. A cabeça, os acessórios e o casaco são peças ligadas à hierarquia. Há encaixes para chapéu e colar. Os controles são reutilizáveis, mas o GLB isolado não inclui a atuação, a iluminação ou a lógica das íris. O protótipo não tem corpo inteiro nem rig para caminhar.

A voz de teste é Microsoft Maria, pt-BR, sintetizada localmente com SAPI. `tools/Voz.cs` gera `assets/voz.wav` no Windows com a voz instalada. `node tools/edit.mjs` recorta as pausas dessa gravação específica para criar `assets/fala.wav`. O WAV final já está pronto para a VPS. Para uma fala diferente, substitua diretamente `assets/fala.wav` por 15 s de áudio mono, ajuste os tempos em sequence.js e atualize os testes de fala. O sistema segue intensidade, não identifica consoantes ou fonemas. O teste de alinhamento avalia o transporte do áudio, não a qualidade artística da dublagem.

## Revisão

Observe o olhar pensativo no início, a desconfiança em 2,4 s, a confusão em 3,8 s, a surpresa em 5 s, o medo em 6,1 s, a raiva em 7,4 s, a tristeza em 9,3 s e a alegria em 12,5 s. O roteiro inclui um segundo momento de surpresa antes do sorriso final. A altura das pálpebras e das sobrancelhas, a curva dos lábios e a orientação da cabeça variam continuamente.
