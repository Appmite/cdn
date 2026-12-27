# RCF · Distribuição estática do AppmiteUI

Este RCF especializado está subordinado ao [RCF global da organização Appmite](https://github.com/Appmite/RCF-transversal/blob/dev/RCF.md). Sua leitura, consulta e observância são obrigatórias em toda revisão. Em conflito prevalece o global. A revisão de impacto e as adaptações nos demais repositórios atingidos são condição de conclusão. Esta especificação define o destino e os critérios de aceite. O suporte comprovado depende das evidências indicadas.

## A1. Fronteira

O canal recebe somente artefatos imutáveis, minificados e aprovados para consumo por navegador, individuais ou consolidados. É vedado publicar site, HTML, demo, fontes internas, testes, ferramentas ou dependências não escolhidas. Documentação, RCF e licenças de gestão ficam fora da raiz servida. As informações obrigatórias de autoria e licença acompanham os artefatos conforme o respectivo formato.

## A2. Endereçamento e proveniência

O produtor identifica produto, versão exata, perfil, formato, dependências, arquivo, tamanho, MIME, licença e integridade. O endereço lógico segue produto / versão / perfil / arquivo. Composições recebem identidade própria e lista imutável de versões incluídas. Não substituir bytes em URL publicada, reutilizar versão para conteúdo diferente nem obrigar o consumidor individual a baixar uma composição. Preservar caminhos existentes. Mapear nomes e versões reais antes de anunciar endereços.

HTML dos exemplos pertence ao consumidor e ao portal. SCSS/TSX permanece no pacote de origem. Para Vanilla, publicar só a parcela CSS utilizável e os recursos selecionados e, separadamente, JS nativo aplicável. Excluir código de componentes incompatíveis. Manter as provas e a relação de integridade por versão no registro do produtor.

## A3. Aceite e retorno

GitHub Pages em cdn.appmiteUI.jcem.pro é o destino planejado. Verificar URL, corpo, MIME, status de ausentes, CORS para cada tipo de consumo, cache frio e quente, compressão efetiva, integridade e ausência de fallback HTML em sucesso. Conferir conteúdo obtido contra o hash do produtor, uso independente e composição em origem distinta. Se a hospedagem não atender, registrar a lacuna e bloquear promoção. Em falha, apontar o consumidor à versão anterior preservada. FT-030 cobre offline no produtor, FT-033 o consumo e FT-039 a origem do release.

## A4. Matriz de promoção

Um perfil só pode ser anunciado depois da conferência de origem, conteúdo recebido e retorno ao conjunto anterior. Aplicar os [contratos globais](https://github.com/Appmite/RCF-transversal/blob/dev/CONTRATOS.md) conforme a [matriz local](PROMOCAO.md).

### A4.1 Superfície servida

Pelo [protocolo de G5](https://github.com/Appmite/RCF-transversal/blob/dev/PROTOTIPACAO.md), o canal recebe do produtor a referência da superfície e da versão aprovada quando houver efeito visual. Uma transferência inalterada não cria um segundo protótipo. Uma troca de fonte, estilo, codificação, ordem ou grafo de dependências exige reconferir o consumidor afetado. Identificar o custo de cada perfil conforme o [ensaio de entrega seletiva](CUSTO.md).

### A4.2 Coexistência de folhas

Exigir do produtor o vínculo entre cada entrada e as propriedades CSS públicas consumidas ou definidas. Testar duas versões e dois produtos nas duas ordens de carga, com e sem cache. A entrega não pode trocar o significado de nome abreviado, importar folha de documento sem opção explícita ou alterar a cor de um elemento externo. A [reconstrução de ButtonX](https://github.com/Appmite/componentes/blob/dev/acervo/6c4449e/README.md) é um caso negativo. Acervo histórico, originais de demonstração e protótipos ficam fora da seleção de release. Erro de entrega não pode devolver outro formato como sucesso nem divulgar parâmetros privados.

### A4.3 Seleção por componente

Correlacionar os artefatos aprovados com o ID no [catálogo](https://github.com/Appmite/componentes/blob/dev/CATALOGO.md), versão e formato. Não inferir caminho público da grafia de um concorrente ou do ID de planejamento. Uma escolha avançada não deve carregar todos os itens das categorias anteriores. Dois aliases não justificam duas cópias do mesmo recurso na composição.

### A4.4 Limite de publicação de temas

Segundo o [contrato de temas](https://github.com/Appmite/RCF-transversal/blob/dev/TEMAS.md), somente as entradas dos dois padrões e respectivos modos pertencem à distribuição. Não catalogar, incorporar, concatenar, espelhar, reescrever ou referenciar por pré-carga os arquivos de temas adicionais. Cada identidade externa permanece em arquivo próprio sob gestão do consumidor. A folha externa não integra o grafo de publicação do canal.

Conferir o pacote, a resposta descomprimida e os pedidos transitivos sem seleção externa. Preservar nomes e ordem de camadas públicas usados por folhas ausentes no build. Na prova de integração medir à parte o corpo escolhido pelo consumidor em cache frio e quente. Alternar modo sem requisitar outra folha do mesmo tema. Bloquear promoção por perda de contrato, colisão entre versões ou presença de tema adicional no canal.

### A4.5 Promoção compatível e reversão

Na [homologação](https://github.com/Appmite/RCF-transversal/blob/dev/ENGENHARIA.md) exigir do produtor a relação imutável entre revisão, perfil, formato, IDs, operações, classe G3 comprovada, versão do contrato visual, estrutura, entradas e dependências. O registro pertence ao dossiê da entrega. Não criar requisição obrigatória no cliente.

Antes de atualizar o endereço público conferir o conjunto no destino de ensaio, inclusive cache frio, cache anterior aquecido, falha de um fragmento e inversão das folhas. Instalar a mesma seleção em página incorporada sem adesão e em documento próprio. Comparar os nomes públicos e os efeitos computados após as transformações. Recusar a versão se o arquivo recebido conservar nomes mas perder o leitor, trocar a camada ou reintroduzir efeito global. A ausência de um tema externo no pacote é condição de conformidade.

Manter endereços de versões imutáveis. Promover apenas a referência ao conjunto íntegro. Falha de ativo ou metadado exige sustar a promoção e preservar ou restabelecer a referência anterior, com sua própria relação de dependências. Verificar uma leitura nova e uma anterior em cache. Não servir bytes antigos sob identidade nova. Comunicar o estado para a documentação e a oferta sem atribuir ao canal a decisão de compatibilidade funcional.
