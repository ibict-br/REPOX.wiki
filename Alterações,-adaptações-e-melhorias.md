#Alterações, adaptações e melhorias feitas
***
O  código original da [Europeana](https://github.com/europeana/REPOX) atendia, em grande maioria, as necessidades do IBICT. Surgiu a necessidade de saciar algumas especifidades através de codificação para adaptação do framework ao modelo de negócio da instituição.
Essas melhorias, sobre a égide do código aberto, estão disponíveis nesse repositório e com grande satisfação compartilhados.
***
Surgiram as seguintes demandas que necessitaram de tratamento específico:

##Padronização do conteúdo ao UTF-8.

Por coletar de diversas fontes o REPOX a habilidade de identificar, converter e reportar caracteres que não estejam em conformidade com o padrão UTF-8 se mostrou necessário. Primeiramente identificar, não simplesmente existem caracteres não conformes com as regras de formação do UTF-8, mas também existem aqueles casos onde o código é valido, mas o valor não está mapeada a um sinal gráfico. Com o erro identificado é necessário converter a codificação a um caractere curinga: "�". Finalmente é necessário reportar isso, para que o erro seja tratado na fonte.

No código original (resultado do *fork*) foi adicionado tratamento para codificações na janela entre U+100000 E U+10FFFD. Resultado do sítio da [unicode](fonte: http://www.unicode.org/charts/PDF/U100000.pdf):


    Supplementary Private Use Area-B
    Range: 100000-10FFFD
    The Supplementary Private Use Area-B block encompasses the entire range of Plane 16.
    The range U+100000..U+10FFFD is entirely designated for private use.
    The last two code points on the plane, U+10FFFE..U+10FFFF, are designated noncharacters.
    Consequently, no character code charts or names lists are provided for the majority of this block,
    except that a chart and names list are provided for the last 128 code points, to show the location of the noncharacters.
    See http://www.unicode.org/charts/PDF/U10FF80.pdf


Tendo em vista esses ranges o filtro por caracteres não UTF-8 e caracteres UTF-8 mas sem mapeamento ficou da forma abaixo, conforme consta na classe pt.utl.ist.util.XmlUtil:

    if ( ((codePoint >= 0x20) && (codePoint <= 0xD7FF))  ||
       ((codePoint >= 0xE000) && (codePoint <= 0xFFFD))  ||
       ( codePoint <= 0x20    &&
       ( codePoint == 0x9 || codePoint == 0xA || codePoint == 0xD ) ) //HT, LF, CR
    )

Além do tratamento feito analisando o código do `Unicode code point` também é feita uma conversão através do `CharsetDecoder`, classe desenhada para lidar com os diferentes detalhes do processo de decodificação. Também disponibiliza implementação para tratamento de erros e diferentes [*charsets*](http://docs.oracle.com/javase/7/docs/api/java/nio/charset/CharsetDecoder.html).

##Reporte de eventos

Uma vez o erro identificado é necessário o reportar, tornando possível, mesmo com o evento remediado ou tratado, aos operadores do sistema tomarem as medidas suficientes para acionar os atores na origem.

O erro de codificação não é o único erro informado, mas todos aqueles que são essenciais para a integração entre os nós do Harvesting.

Ao criar o evento são passados os parâmetros:
- evento
- url
- identificador
- especificação
- ação tomada
- detalhamento

###Evento

   O evento define o acontecimento, algo que foi especificado como item de *report*. Não se limita apenas a retratar os os erros de conversão de caracteres.
   Esse evento nunca será NULL ou vazio.
   Para novas codificações, e afim de identificar mais facilmente os eventos de *report* o texto `IRT_EV_` é pré apendado antes do nome da constante do evento. Atualmente os seguintes eventos são identificados e reportados:

	public final static String IRT_EV_WRONG_UTF_CODE       =
  	   "non UTF-8 character identified";
	public final static String IRT_EV_MAX_RETRIES_EXCEEDED = 
	   "max number of retries exceeded";
	public final static String IRT_EV_GENERIC_ERROR        =
	   "error returned by the server";
	public final static String IRT_EV_PAGE_NOT_FOUND       = 
	   "the requested page was not found";

- IRT_EV_WRONG_UTF_CODE

   O evento `IRT_EV_WRONG_UTF_CODE` retrata ocorrências onde um caractere com codificação não UTF-8 foi encontrado.

- IRT_EV_MAX_RETRIES_EXCEEDED

   O evento `IRT_EV_MAX_RETRIES_EXCEEDED` retrata ocorrências onde o número de tentativas de conexão com a fonte é excedido.

- IRT_EV_GENERIC_ERROR

   O evento `IRT_EV_GENERIC_ERROR` retrata ocorrências onde um erro é retornado pelo servidor de origem. Como esse erro pode ser plural, não é possível o mapear de forma exata. Esses eventos são retratados como genéricos.

- IRT_EV_PAGE_NOT_FOUND

   O evento `IRT_EV_PAGE_NOT_FOUND` retrata ocorrências onde o servidor de origem não foi encontrado.


###URL

   URL alvo da operação. Caso seja uma operação de Harvesting, por exemplo, terá o endereço do servidor.

###Identificador

   Identificação mais específica do que a URL. Nos casos de resultado de Harvesting será o elemento XML *identifier*.

###Especificação

   Conteúdo do elemento *spec* do resultado do Harvesting. Também, para implementações futuras pode ser utilizado para uma especificação mais detalhada do evento.

###Ação tomada

   Diante do evento adverso, informa a ação que foi tomada pelo sistema. O padrão `IRTACT_` é pré apendado no nome da constante para identificar a ação tomada.

	public final static String IRTACT_UNMET_CHAR_REPLACED = 
           "non UTF-8 character replaced";
	public final static String IRTACT_HARVESTING_ABORTED  =
           "harvest aborted";
	public final static String IRTACT_RESUME_FROM_FIRST   =
           "harvest resumed from the first source";

   É importante salientar que as ações tomadas não têm relação de um para um com os eventos. Em teoria qualquer ação pode ser relatada com qualquer evento. Na prática algumas possibilidades não fazem semântica entre si.

###Detalhamento

   Campo detalhando o evento, onde é esperado um texto mais longo e específico. Nos casos de erro de codificação UTF-8 os caracteres errados.

   Para cada um desses parâmetros foi criado um respectivo Dublin Core estendido. Na mesma ordem acima apresentados são os correspondentes:

- dc.date.occurrence
- id
- dc.description.report
- dc.identifier.oai
- dc.description.action
- dc.description.details

A chamada do report é feita através de métodos estáticos. Exemplo de chamada:


            IntegrationReport.Report(
				IntegrationReport.IRT_EV_GENERIC_ERROR,
				sourceUrl,
				"",
				"",
				IntegrationReport.IRTACT_HARVESTING_ABORTED,
				item.getFirstChild().getTextContent() );

##Escrita de logs de report

   Novos arquivos de log são criados utilizando o framework Log4J, os arquivos serão criados na virada do dia ou quando o servidor é reiniciado. Conforme necessidade de melhor identificação dos campos um header é pré apendado nos arquivos, contendo os parâmetros acima relatados, sendo eles: 

    dc.date.occurrence, id, collection, dc.description.report dc.identifier.oai dc.description.action dc.description.details


##Alterações Periféricas

   Para chegar no resultado esperado algumas implementações periféricas foram feitas:

###Criação de exceções

   Criação da classe `WrongUTFCodingException` para não contaminar partes do código onde o report não faz parte. Essa exceção é jogada para a chamadora, onde, atualmente, é tratada pela `HarvesterVerb`. Mais especificamente no método harvest(url).

   Criação da classe `HeaderPatternLayout`, que herda de `PatternLayout` possibilitando a criação de *headers* nos logs do Log4J, tornando fácil ao utilizador do sistema alterar o cabeçalho conforme suas necessidades.
