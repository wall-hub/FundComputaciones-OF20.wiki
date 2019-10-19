# Tarea 3

Nombre: Yorki Manuel Correa Jimenez

Fecha de entrega: 1/10/2019


## Sistema de numeración
Se conoce como un sistema de numeración un conjunto finito de símbolos que se emplea con algún método para asignar numerales, o símbolos numéricos, a los números. Hay diversos sistemas que han sido, o son actualmente empleados. Lo que interesa son los principios y conceptos implicados que las particularidades sistémicas. El número de símbolos es finito, varía desde dos hasta treinta o más en otros.
## Conversión de decimal a binario
Para hacer la conversión de decimal a binario, hay que ir dividiendo el número decimal entre dos y anotar en una columna a la derecha el resto (un 0 si el resultado de la división es par y un 1 si es impar). La lista de ceros y unos leídos de abajo a arriba es el resultado.
![Decimal a binario](https://www.google.com/search?q=conversion+de+decimal+a+binario&sxsrf=ACYBGNRmSIjTRgGuKXCsDNeQ8jv57rQGTg:1571447788880&tbm=isch&source=iu&ictx=1&fir=zh719WBDpkn84M%253A%252CKd_gEIFaMbB4JM%252C_&vet=1&usg=AI4_-kTN6AUS9L56duBoQ0102J-DjeZqXw&sa=X&ved=2ahUKEwim2_SZk6flAhVDJKwKHfFWCRoQ9QEwAHoECAMQAw#imgrc=zh719WBDpkn84M:)







## Conversión de binario a decimal
La conversión de binario a decimal y viceversa exige la comprensión de qué es un sistema binario y qué es un sistema decimal. Empecemos por el más sencillo y el que todo conocemos: el sistema decimal. El sistema decimal es un método desarrollado por matemáticos indios, que posteriormente los árabes introdujeron en Europa. Es el método que se utiliza en casi todo el mundo. El conjunto de símbolos empleados en el sistema decimal se compone de diez cifras. Estas cifras son  cero (0) – uno (1) – dos (2) – tres (3) – cuatro (4) – cinco (5) – seis (6) – siete (7) – ocho (8) y nueve (9). Ellas se utilizan para representar la posición de las potencias del número diez. Si tomamos el número 19 847, cada cifra representa un valor que debemos multiplicar por una potencia de diez según su posición. Empezamos de derecha izquierda, y el primer valor representa 100, luego 101, 102, 103  y así sucesivamente. Las cifras nos permiten saber cuántas veces se repite esta potencia. Por ejemplo, en el número 34, tenemos el primer valor, 4 que representa que la potencia 10 se repite 4 veces. Luego le sigue el valor 3 que representa que la potencia 101 se repite 3 veces. Veámoslo con más claridad en el siguiente ejemplo.  








## Operación con números binarios
### Suma de números Binarios
Las posibles combinaciones al sumar dos bits son
•	0 + 0 = 0
•	0 + 1 = 1
•	1 + 0 = 1
•	1 + 1 = 10
      100110101
    +  11010101
    ———————————
     1000001010
Operamos como en el sistema decimal: comenzamos a sumar desde la derecha, en nuestro ejemplo, 1 + 1 = 10, entonces escribimos 0 en la fila del resultado y llevamos 1 (este "1" se llama  arrastre). A continuación se suma el acarreo a la siguiente columna: 1 + 0 + 0 = 1, y seguimos hasta terminar todas la columnas (exactamente como en decimal).
 
### Resta de números binarios
El algoritmo de la resta en binario es el mismo que en el sistema decimal. Pero conviene repasar la operación de restar en decimal para comprender la operación binaria, que es más sencilla. Los términos que intervienen en la resta se llaman minuendo, sustraendo y diferencia.
Las restas básicas 0-0, 1-0 y 1-1 son evidentes:
•	0 - 0 = 0
•	1 - 0 = 1
•	1 - 1 = 0
•	0 - 1 = no cabe o se pide prestado al proximo.
La resta 0 - 1 se resuelve, igual que en el sistema decimal, tomando una unidad prestada de la posición siguiente: 10 - 1 = 1 y me llevo 1, lo que equivale a decir en decimal, 2 - 1 = 1. Esa unidad prestada debe devolverse, sumándola, a la posición siguiente. Veamos algunos ejemplos:
Restamos 17 - 10 = 7 (2=345)          Restamos 217 - 171 = 46 (3=690)
        10001                           11011001    
       -01010                          -10101011
       ——————                          —————————
        01111                           00101110

 
