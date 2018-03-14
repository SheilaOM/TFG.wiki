I start from an example of **SATToSE 2017** provided by the teacher.

The code consists of the generation of a **Latex** text that will contain the data of the participants (later, this text is copied to the file _generated.txt_). To do this, the program read the data of a .csv file, in which each line is the data of a participant, and in the line, separated by commas, are the data of these. The file is converted into an array in which each element is a line (a participant) and, in turn, each of the elements is another array with the data of that line (data of each participant).

With this array, a loop is made that cycle through the array (each line), and each time generates a text in **Latex** taking the elements of the "internal" array (the data of each participant).

This text is added to a String, which is the final output.

[Link to commit](https://github.com/SheilaOM/TFG/commit/50b75b647ade165d2fc5fc4041c2b15024574cd2#diff-8cb1b050ee246e48fe3cbc78f119288a)

***
***
Parto de un ejemplo del **SATToSE 2017** proporcionado por el profesor.

El código consiste en la generación de un texto **Latex** que contendrá los datos de los participantes (posteriormente este texto se copia al fichero _generated.txt_). Para ello, lee los datos de un fichero .csv, en el que cada línea son los datos de un participante, y dentro de la línea, separados por comas, están los datos de éstos. Se convierte el fichero en un array en que cada elemento es una línea (un participante) y, a su vez, cada uno de los elementos es otro array con los datos de esa línea (datos de cada participante).

Con este array, se hace un bucle que recorre el array (cada línea), y genera cada vez un texto en **Latex** tomando los elementos del array "interno" (los datos de cada participante).

Este texto se va añadiendo a un String, que es la salida final.

[Enlace al commit](https://github.com/SheilaOM/TFG/commit/50b75b647ade165d2fc5fc4041c2b15024574cd2#diff-8cb1b050ee246e48fe3cbc78f119288a)