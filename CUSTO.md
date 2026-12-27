# Custo de uma entrega seletiva em rede restrita

Exercício de G6 sobre a [árvore Git de boothtml](https://github.com/Appmite/boothtml/tree/e5f8403/dist). Hipótese de [Appmite #4](https://github.com/Appmite/Appmite/issues/4) e [boothtml #1](https://github.com/Appmite/boothtml/issues/1) — uma pasta pode incluir recursos de desenvolvimento ou opcionais que tornariam a inicialização cara se fossem todos enviados.

## Medição

Em Node 22.21.0 obter os bytes originais de cada blob de e5f8403 com git show, sem conversão de fim de linha. Medir comprimento, gzip de nível 9 e Brotli de qualidade 6 separadamente por arquivo. Somar as saídas comprimidas individuais. Os conjuntos são cumulativos. Excluir mapas de fonte, declarações, testes e o diretório strtransformjs do recorte. Não executar os scripts.

| Conjunto sob dist | Arquivos | Bruto em bytes | gzip | Brotli | Tempo teórico a 64 kbit/s com Brotli |
|---|---:|---:|---:|---:|---:|
| boot.js, batchLoad.js, common.js, stringTransform.js, cfg.json e os dois JS de worker | 7 | 19.399 | 6.819 | 6.401 | 0,80 s |
| Anterior e Preact 10.16.0 | 8 | 30.201 | 11.211 | 10.685 | 1,34 s |
| Anterior e preact-router 4.1.1 | 9 | 34.514 | 13.123 | 12.501 | 1,56 s |
| Anterior e i18next 23.2.11 | 10 | 81.668 | 26.647 | 25.624 | 3,20 s |
| Anterior e Babel 6.26.0 | 11 | 872.904 | 244.559 | 217.998 | 27,25 s |

O último acréscimo representa 192.374 bytes Brotli e cerca de 24,05 segundos nas condições hipotéticas. O cálculo multiplica bytes por oito e divide por 64.000. A taxa é um parâmetro de estudo. Não representa toda conexão 2G. O tempo exclui conexão, cabeçalhos, latência, contenção, retransmissão e processamento. Nenhum número afirma que o navegador efetivamente busca toda a pasta ou que os sete itens iniciais bastam para executar um produto.

## Decisão para o canal

A mera presença no repositório não justifica pré-carregamento, inclusão no agregado nem replicação em CDN. O perfil inicial deve comprovar seu grafo real. Um compilador entregue ao navegador exige prova de necessidade no perfil selecionado e comparação com preparação anterior à publicação. Medir custo do item individual, conjunto, primeiro acesso, retorno e atualização separadamente.

Para auditar a rede comparar o manifesto pretendido com o corpo obtido, a codificação anunciada, o registro do servidor e [transferSize](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceResourceTiming/transferSize). Valor zero isolado pode refletir cache ou visibilidade restrita de outra origem. Registrar ainda bytes codificados, decodificados e custo de avaliação. O [diagnóstico do produtor](https://github.com/Appmite/boothtml/blob/dev/DIAGNOSTICO.md) encontrou divergências de caminho e capacidade nas alternativas. A promoção continua bloqueada.
