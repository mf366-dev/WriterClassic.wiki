Versão Portuguesa.
Este artigo refere-se às versões 7.0.4+.

# AVISO!
**ALTERAR QUALQUER UMA DESTAS DEFINIÇÕES DE FORMA INCORRECTA FARÁ COM QUE O WRITERCLASSIC NÃO FUNCIONE! SE NÃO SABE O QUE ESTÁ A FAZER, NÃO ALTERE NADA!!!

# Idioma
Para alterar o idioma do WriterClassic, é necessário alterar o(s) seguinte(s) ficheiro(s):
```
config/lang.txt
```
O conteúdo deste arquivo deve conter **apenas** duas letras.

Os idiomas possíveis são:
* br (Português - Brasil)
* cs (Checo)
* de (alemão)
* el (grego)
* en (inglês - EUA)
* es (Espanhol - Espanha)
* fr (Francês - França)
* it (italiano)
* nb (norueguês)
* pt (Português - Portugal)
* sk (Eslovaco/Eslovaco)
* sv (Sueco)
* uk (ucraniano)

Estas são todas as possibilidades para a versão 7.0.4+

# Tema
O tema é um ficheiro *.json, logo requer ainda mais atenção.

O ficheiro é o seguinte:
```
config/theme.json
```

A estrutura deve ser esta:
```
{
    "cor": "1",
    "ct": "2",
    "fg": "3",
    "mfg": "4",
    "menu": "5"
}
```

Ou esta:

```
{"color": "1", "ct": "2", "fg": "3", "mfg": "4", "menu": "5"}
```

Não se esqueça das indentações para a primeira estrutura! Ou pode utilizar a outra estrutura, na horizontal.

Não se esqueça de substituir cada número de 1 a 5 pelo código HEX da sua cor.

Abaixo está uma lista que mostra que os números à esquerda devem ser substituídos pela cor desejada para cada situação à direita.
* 1 -> Cor de fundo do WriterClassic
* 2 -> Cor do cursor (não é o cursor propriamente dito, é o cursor de texto, a barra que aparece e fica alternando entre visível e invisível quando o editor de texto é selecionado - se não sabe o que é isto, use o mesmo valor que usou em 3)
* 3 -> Cor de primeiro plano (a cor do texto que escreve)
* 4 -> [APENAS LINUX] Cor de primeiro plano do menu (a cor do texto nos menus)
* 5 -> [APENAS LINUX] Cor de fundo do menu (a cor do fundo do menu)

Para os [LINUX ONLY], se estiver a utilizar Windows ou MacOS, qualquer cor serve (visto que estes argumentos serão ignorados) - MAS NÃO O DEIXE EM BRANCO!

Se está a criar um tema que vai distribuir e é um utilizador de Windows/MacOS, é altamente recomendável que também personalize corretamente o menu, mesmo que essas cores só sejam visíveis no Linux.

# Fontes
As fontes são armazenadas neste ficheiro:
```
config/font.json
```

A estrutura deve ser a seguinte, uma vez que estamos a lidar com um ficheiro JSON:
```
{
    "font-type": "1",
    "font-size": 2
}
```

Ou, em vez disso, faça, na horizontal:
```
{"font-type": "1", "font-size": 2}
```

Não se esqueça de substituir os números pelo seu significado:
* 1 -> O nome de uma família de fontes instalada.
* 2 -> O tamanho desse mesmo tipo de letra quando há texto escrito no editor.


# Tamanho da janela
O tamanho da janela quando esta abre é uma string definida no seguinte ficheiro:
```
config/geom.txt
```

O valor deve ser como o seguinte:
```
1x2
```

Não se esqueça de substituir:
* o 1 pelo valor da largura (da janela)
* o 2 pelo valor da altura (da janela)

# Verificar se há atualizações na inicialização
O mais simples é o seguinte ficheiro de configuração:
```
config/startup.txt
```

O valor dentro do arquivo deve ser ou: `1` ou `0`, onde:
* 1 é Verdadeiro: verifica se há atualizações na inicialização
* 0 é Falso: não verificar se há atualizações na inicialização


> # Obrigado por usar o WriterClassic! :heart:

Dúvidas? Não hesite em criar uma Discussão!