# Decisões de distribuição por perfil

Aplicação de G3, G6 e [RCF-transversal #6](https://github.com/Appmite/RCF-transversal/issues/6) à entrega pelo navegador. A identidade de cada lote reúne titular, revisão do produtor, versão imutável, formato, dependências e manifesto de integridade. Aprovação do conjunto não autoriza distribuir separadamente um item ainda sem prova individual.

| Entrada | Aceitar somente com | Recusar |
|---|---|---|
| CSS e HTML puro | Função útil comprovada pelo produtor e classificação total ou parcial identificada no manual. Servir apenas os estilos e assets aplicáveis. | Folha de item incompatível, HTML de demonstração ou JS implícito. |
| CSS e JS nativo | Capacidade e ordem de carregamento documentadas, teste em navegador sem bundler e limites por módulo. | Incluir framework do portal ou módulo de controle não escolhido. |
| SCSS e TSX | Encaminhar ao pacote do produtor com fontes e tipos por revisão. | Servir fontes como saída minificada de navegador. |
| Agregado | Lista de versões fechada, ordem de estilos, símbolos e dependências únicas conferidos. | Alterar dependência sem nova identidade ou tornar agregado obrigatório. |
| Offline | Ensaio de zero requisições externas pelo produtor. | Dependência oculta de CDN, inclusive fonte ou ícone. |

## Caso de recusa

O [ensaio do produtor](https://github.com/Appmite/RCF-transversal/blob/dev/OTIMIZACAO.md) obteve menor soma bruta no conjunto dividido, com aumento no caminho individual. Repetir por URL de entrada com dependências efetivamente alcançadas, cache vazio e aquecido. Registrar conteúdo descomprimido, bytes transmitidos, codificação, requisições, tempo, memória e alteração de comportamento. Não promover com base apenas na soma do conjunto. A [falha Sass de ButtonX](https://github.com/Appmite/componentes/blob/dev/ESTUDO.md) também impede inferir prontidão pelo sucesso de MenuX.

## Conferência e retorno

1. C1 e C8 vinculam caminho a versão e arquivo. Conferir manifesto do produtor, licença, MIME, hash dos bytes decodificados, CORS, política de cache, status e origem final. Um erro retornado como HTML com status de sucesso reprova.
2. C2, C3 e C4 abrangem candidato, homologado e retirado de promoção. Comparar cada entrada em página vazia e com versão vizinha. Rejeitar efeito colateral que altere o outro consumidor.
3. C5, C6 e C7 permanecem testes do produto servido. Repetir submissão, largura restrita e teclado com o arquivo remoto e comparar ao artefato local aprovado. Não conceder conformidade a um controle pela simples disponibilidade da URL.
4. Em divergência suspender o anúncio da nova versão, manter os endereços anteriores, restaurar no consumidor a referência e a integridade anteriores em conjunto e repetir a verificação em origem distinta. Preservar a versão recusada como evidência interna. Retomar somente após nova prova.

Não há publicação de binários neste ciclo.

O [caso de rede restrita](CUSTO.md) quantifica o custo marginal dos opcionais usando blobs do produtor.
