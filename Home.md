# Tabela decisões/condições

| Decisão | Condição | Situação para True  | Situação para False   |
| ------- |------------| ----- | ------- |
| 80 | index < text.length() | index < text.length()| index >= text.length()
| 80 | Character.isWhitespace(text.charAt(index)) |String text na posição index é espaço em branco| String text na posição index não é espaço em branco 
| 85 |index < text.length() | index < text.length()| index >= text.length()
| 87 | !termitateOnEndBraceOnly | terminateOnEndBraceOnly == false| terminateOnEndBraceOnly == true 
| 87 | count == 0 | count == 0| count != 0
| 87 | Character.isWhitespace(c) | c é espaço em branco| c não é espaço em branco
| 91 | c == '}' | c == '}' | c != '}'
| 91 | (--count) < 0 | (count-1) < 0 | (count-1) >= 0
| 93 | c == '{' | c == '{' | c != '{'

# Casos de teste

| Caso<br>de<br>Teste | Entrada | Saída Esperada |
| :--------: | -------- | -------- |
| 1 | text = " "<br>startIndex = -1<br> terminateOnEndBraceOnly = false  |  ""   |
| 2 | text = "  test case"<br>startIndex = -1<br> terminateOnEndBraceOnly = false  |  "test"   |
| 3 | text = "  test case"<br>startIndex = -1<br> terminateOnEndBraceOnly = true  |  "test case"   |
| 4 | text = "jabRef}test"<br>startIndex = -1<br> terminateOnEndBraceOnly = true  |  "jabRef"   |
| 5 | text = "{jabRef}"<br>startIndex = -1<br> terminateOnEndBraceOnly = true  |  "{jabRef}"   |
| 6 | text = " { jabRef } "<br>startIndex = -1<br> terminateOnEndBraceOnly = false  |  "{ jabRef }"   |
| 7 | text = "{ jabRef "<br>startIndex = -1<br> terminateOnEndBraceOnly = true  |  "{ jabRef "   |
