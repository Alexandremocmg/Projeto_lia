# Lia • Relatório da demonstração

**Validação local concluída. Validação na VPS pendente.** O projeto foi construído e executado no Windows, sem sessão remota disponível. A pasta inicial estava vazia. O arquivo MP4 acompanha a entrega separadamente do ZIP.

## Ambiente e desempenho observados

| Medida | Resultado |
| --- | --- |
| Processador | Intel Core i7-1365U, 12 processadores lógicos |
| Memória física | 31,67 GiB |
| Ferramentas | Node 24.24.0, Playwright 1.62.1, Chrome, Three.js 0.186.1 |
| WebGL 2 | ANGLE Vulkan, SwiftShader Device (Subzero), software |
| Vídeo | H.264, 1280 × 720, 24 fps, 360 quadros, 15 s |
| Fala | Português brasileiro, AAC mono, 48 kHz, 15 s decodificados |
| Tamanho | 11.534.424 bytes |
| Produção dos quadros | 146,61 s somados, incluindo a espera pelo codificador |
| Tempo das sessões úteis | 175,17 s, cerca de 2,06 quadros produzidos por segundo |
| Pico amostrado de memória | 1.003,27 MiB de conjuntos de trabalho somados |
| CPU na sessão mais longa | 1.206,69 segundos de CPU do navegador em 139,96 s de relógio, cerca de 8,6 núcleos em média |

A renderização sofreu interrupções por bloqueio de telemetria no ambiente local. O resultado combina os quadros 0–23, 24–47 e 48–359. As retomadas foram feitas em quadros-chave. O tempo de 175,17 s soma apenas as sessões até os pontos salvos e a conclusão da última sessão. Exclui tentativas descartadas, espera entre sessões e verificações posteriores. A medição inclui três inicializações. A memória inclui Node e processos do Chrome, pode contar páginas compartilhadas em duplicidade e não é uma medição contínua. Consulte `out/metrics.json` para ver as amostras.

A única versão local de FFmpeg encontrada oferecia PNG e VP8, sem H.264 ou AAC. A exportação local utilizou WebCodecs e empacotamento MP4 em JavaScript. A versão destinada à VPS envia os quadros pelo pipe do FFmpeg completo. O tempo local não representa o custo numa VPS de 2 vCPU. A disponibilidade de navegador, dependências, WebGL 2, codecs, RAM e disco do servidor ainda precisa ser medida com `sh tools/vps.sh`. O modo 1080p também não foi testado.

## O que foi verificado

- Os três testes automatizados passaram. Eles examinam dados reais dos morph targets e esqueleto no GLB, presença das oito poses, continuidade das curvas, piscada e resposta ao WAV.
- O GLB foi recarregado para a cena. Foram inspecionados quadros em plano médio, close e durante o fechamento e a reabertura dos olhos. O sorriso foi reduzido e o broche aproximado do casaco após a primeira revisão.
- A folha `out/expressoes.jpg` mostra oito momentos extraídos do MP4. O arco das sobrancelhas e a abertura dos olhos diferenciam bem raiva, medo e surpresa. Pensativo e desconfiança dependem mais da direção do olhar e da assimetria das sobrancelhas.
- Os 360 pacotes de vídeo correspondem aos bytes do MP4, com instantes de apresentação iguais ao índice dividido por 24, arredondado ao microssegundo. A decodificação individual produziu 360 miniaturas distintas. Na primeira reprodução com a cena 3D carregada, o navegador descartou 3 quadros de exibição. Na reprodução isolada, exibiu os 360 sem perdas. Veja `out/playback.json`.
- O áudio foi escutado e as frases estão completas. O envelope da faixa AAC apresentou correlação de 0,99999 com a fonte. A maior correlação ocorreu em 0 ms, medida em passos de 10 ms. A análise compara o áudio antes e depois da codificação. Ela não mede correspondência de fonemas.

## Limites de qualidade

A personagem é um busto e a voz sintética de teste tem pouca variação dramática. A abertura da boca usa a energia da voz em conjunto com a expressão. Ainda faltam fechamentos específicos para sons como P, B e M, visemas e uma avaliação com interpretação de voz natural. A movimentação das íris depende do controlador Three.js e as roupas estão preparadas para substituição manual. O modelo não inclui animações de corpo inteiro. A iluminação usa fontes artísticas e cores nos vértices, sem simulação de tecido ou cabelo.

O próximo teste de aceitação é executar o pacote na VPS e avaliar lado a lado o vídeo gerado pelo FFmpeg, as métricas do servidor e a atuação no close.
