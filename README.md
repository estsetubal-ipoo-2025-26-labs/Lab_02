# Lab 2 - Descrição de algoritmos com **fluxogramas** (ciclos, funções e arrays)

## Aplicação Flowgorithm

Deverá desenvolver os seguintes algoritmos com recurso à aplicação [Flowgorithm](http://www.flowgorithm.org/index.html).

Recomenda-se que elabore cada algoritmo como uma _função_ independente, através de `Program > AddFunction...` .

Para alternar entre a execução de exercícios diferentes, adicione apenas um bloco `Call` no algoritmo `Main`, invocando o algoritmo respetivo.

> [!CAUTION]
> Não se esqueça de guardar o seu trabalho! A aplicação permite guardar o "projeto" através de `File > Save As...` (ficheiro com extensão `.fprg`). Mais tarde, pode voltar a abri-lo na aplicação.

## Exercícios :pen:

1. Crie um algoritmo (`GuessNumber`) que:

    - Gere aleatoriamente um número inteiro (recorde a função `Random` do laboratório anterior) no intervalo `[1, 10]` e o guarde numa variável chamada `secret`.
  
    - Num ciclo (escolha o tipo mais apropriado) peça ao utilizador para adivinhar o número secreto: deve solicitar uma tentativa e comparar com o número secreto. Se for igual, ganhou; caso contrário, repete a solicitação. O algoritmo só termina quando o utilizador acertar no número secreto.

---

2. Modifique o algoritmo anterior para fornecer no máximo 5 tentativas ao utilizador. Cada vez que solicitar uma tentativa, deverá informar do número de tentativas restantes.

---

3. Crie um algoritmo (`EvenRange`) de um programa que solicita ao utilizador os limites inferior e superior de um intervalo aberto de <u>números naturais</u> e **imprima todos os números pares nesse intervalo** e a **soma** destes.

    <br/>

    :keyboard: Execução exemplificativa desejada:

    ![](EvenRange.png)

    > :warning:
    >
    > Note que se pretende trabalhar apenas com números naturais, pelo que não devem ser aceites números negativos do utilizador. Para tal, crie e reutilize a função `ReadNatural` descrita nos slides TP. Esta irá garantir que o utilizador fornece um número natural, caso contrário, volta a solicitá-lo.

---


4. Crie um algoritmo (`MaxTemperature`) de um programa que irá registar todas as temperaturas atmosféricas numa semana e indicar qual foi o dia "mais quente" 🌡️. 
   
   Deverá utilizar um *array* de inteiros de tamanho 7 para guardar as temperaturas introduzidas. Vamos considerar que a semana começa no Domingo e acaba no Sábado, ou seja vamos fazer a seguinte correspondência entre números e dias da semana:

   Dia da semana | Nome do dia
   :---: | :---:
   0 | Domingo
   1 | Segunda
   2 | Terça
   3 | Quarta
   4 | Quinta
   5 | Sexta
   6 | Sábado

    :keyboard: Execução exemplificativa desejada:
    
    <img src="Temperatures.png" style="zoom: 80%;" />
    
    <br/>

    Note que o programa deverá apresentar no final o **nome do dia** mais quente da semana.

    - Para esse efeito, crie o algoritmo (`DaysWeek`) para uma função que **recebe como parâmetro um dia de semana** (i.e., `[0, 6]`) e **retorna o nome do dia da semana** correspondente; se a função receber um dia inválido, devolve `"(Dia inválido)"`. 

    <br/>

    :question: Como se comporta o seu algoritmo quando a temperatura máxima ocorreu em mais de um dia da semana?

    <br/>

    :+1: Melhoria sugerida: quando possuir a função `DaysWeek`, modifique o texto de solicitação das temperaturas para informar do dia pretendido, e.g., em vez de `"Temperatura do 1º dia?:"`, surgir `"Temperatura de Domingo?:"`


> [!TIP]
> O mapeamento dos dias da semana corresponde exatamente aos índices `[0, 6]` do array a utilizar para armazenar os valores introduzidos. Num ciclo apropriado deverá solicitar cada uma das temperaturas e armazená-las nas posições consecutivas do array. Depois, deverá percorrer esse mesmo array e encontrar o índice que possui o maior valor. Quando descobrir esse índice, use a função `DaysWeek` para obter o nome do dia.

---

5. Pretende-se criar um algoritmo que solicita uma _password_ com `N` caracteres e a valida, segundo determinadas regras. Iremos fazer uso de funções individuais para tratar de cada uma das regras impostas.

    <br/>

    O Flowgorithm possui algumas [funções disponíveis](http://www.flowgorithm.org/documentation/language/intrinsic-functions.html) para trabalhar com *strings*, nomeadamente:

    ![](Flowgorithm_Strings_Functions.png) 

    :bulb: **Isto significa que uma *String* pode ser considerado um "array de caracteres", onde o primeiro caractere ocupa a posição `0`**. Logo, `Len("Olá")` retorna `3` e `Char("Olá", 1)` retorna `"l"`.

    <br/>

    :muscle: Considere a seguinte abordagem baseada em _**decomposição**_, utilizando **funções** para realizar pequenas tarefas que serão depois compostas para obter a solução final. As funções que deverá implementar são as seguintes:

    1. `PrintRules` - enumera (apenas apresenta ao utilizador) as regras a obedecer:

       - "O primeiro caractere tem de ser um dígito." 

       - "Tem de conter pelo menos um dos seguintes caracteres: `#`, `*` ou `@`."

    2. `IsFirstDigit` - **recebe por parâmetro uma String** (a password) e verifica se o primeiro caractere é um dígito, i.e., **retorna um valor _booleano_**.

    3. `HasSpecialChar` - **recebe por parâmetro uma String** (a password) e verifica se nesta existe, pelo menos, um dos caracteres `#`, `*` ou `@`. 

    4. `HasLength` - **recebe por parâmetros uma String** (a password) **e um tamanho** (Integer) e verifica se a _String_ tem o tamanho especificado no segundo parâmetro.

    <br/>

    Implemente, por fim, o algoritmo `CheckPassword`, utilizando estas quatro funçõese onde `N` é igual a 5. Deve mostrar se uma password inserida é válida (cumpre todas as regras) ou se é inválida, mencionando o erro encontrado.

> [!TIP] 
> Se eu tenho uma função que retorna um _booleano_, posso invocar essa função para determinar uma condição, e.g.:
> ![](If_With_Function.png)


## Exercícios autónomos (TPC) :rocket:


6. Crie um algoritmo (`TripleJump`) de um programa que regista os resultados dos saltos em triplo-salto realizados por um atleta. 
   
    <br/>

    No triplo salto os saltos efetuados podem ser considerados _válidos_ ✅ (com registo da marca) ou _inválidos_ :x:. Cada atleta tem 4 tentativas.  

    <br/>

    Solicite o nome do atleta, assim como os resultados das 4 tentativas. Deve ser mostrada a seguinte informação: nome do atleta, resultados obtidos (note que deverá aparecer "X" no caso de um salto inválido) e o melhor resultado. 

    :bulb: Guarde o registo das várias marcas num _array_ de um tipo apropriado (terá de decidir que valor guardar no caso de um salto inválido).

    <br/>

    :keyboard:  Execução exemplificativa desejada:

    <img src="TripleJump.png" style="zoom:80%;" />

---

paula.miranda@estsetubal.ips.pt e bruno.silva@estsetubal.ips.pt