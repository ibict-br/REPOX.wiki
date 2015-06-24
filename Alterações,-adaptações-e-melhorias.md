#Alterações, adaptações e melhorias feitas
***
O  código original da [Europeana](https://github.com/europeana/REPOX) atendia, em grande maioria, as necessidades do IBICT. Surgiu a necessidade de saciar algumas especifidades através de codificação para adaptação do framework ao modelo de negócio da instituição.
Essas melhorias, sobre a égide do código aberto, estão disponíveis nesse repositório e com grande satisfação compartilhados.
***
Surgiram as seguintes demandas que necessitaram de tratamento específico:

##Padronização do conteúdo ao UTF-8.

Por coletar de diversas fontes o REPOX a habilidade de identificar, converter e reportar caracteres que não estejam em conformidade com o padrão UTF-8 se mostrou necessário. Primeiramente identificar, não simplesmente existem caracteres não conformes com as regras de formação do UTF-8, mas também existem aqueles casos onde o código é valido, mas o valor não está mapeada a um sinal gráfico. Com o erro identificado é necessário converter a codificação a um caractere coringa: "�". Finalmente é necessário reportar isso, para que o erro seja tratado na fonte.


==Description==
The design of UTF-8 can be seen in this table of the scheme as originally proposed by Dave Prosser and subsequently modified by Ken Thompson (the <code>x</code> characters are replaced by the bits of the code point):

{| class="wikitable"
|-
!Bits of<br>code point!!First<br>code point!!Last<br>code point!!Bytes in<br>sequence!!Byte 1!!Byte 2!!Byte 3!!Byte 4!!Byte 5!!Byte 6
|-
!&nbsp;&nbsp;7
|U+0000||U+007F
|style="text-align: center;" |1
|<code>0xxxxxxx</code>
|-
!11
|U+0080||U+07FF
|style="text-align: center;" |2
|<code>110xxxxx</code>||<code>10xxxxxx</code>
|-
!16
|U+0800||U+FFFF
|style="text-align: center;" |3
|<code>1110xxxx</code>||<code>10xxxxxx</code>||<code>10xxxxxx</code>
|-
!21
|U+10000||U+1FFFFF
|style="text-align: center;" |4
|<code>11110xxx</code>||<code>10xxxxxx</code>||<code>10xxxxxx</code>||<code>10xxxxxx</code>
|-
!26
|U+200000||U+3FFFFFF
|style="text-align: center;" |5
|<code>111110xx</code>||<code>10xxxxxx</code>||<code>10xxxxxx</code>||<code>10xxxxxx</code>||<code>10xxxxxx</code>
|-
!31
|U+4000000||U+7FFFFFFF
|style="text-align: center;" |6
|<code>1111110x</code>||<code>10xxxxxx</code>||<code>10xxxxxx</code>||<code>10xxxxxx</code>||<code>10xxxxxx</code>||<code>10xxxxxx</code>
|}



