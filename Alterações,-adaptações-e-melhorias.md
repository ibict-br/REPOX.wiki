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

