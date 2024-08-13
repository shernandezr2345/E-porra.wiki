La empresa SoftOne4101 lo ha contratado para desarrollar una aplicación llamada “E-porra” que permita a un usuario administrar apuestas alrededor de carreras de cualquier tipo (caballos, fórmula 1, atletismo, etc). En muchos bares y tiendas locales, las personas se reúnen a ver estas competencias y en algunos casos apuestan sumas de dinero al ganador de una carrera. Estas apuestas son también llamadas pollas, porras o quinielas en diversos países hispanoparlantes.

A través de esta aplicación, el usuario podrá llevar el registro de las apuestas que hacen los apostadores en una carrera, con el propósito de poder pagar correctamente a quienes hayan acertado con el resultado de dicho evento. Para iniciar el contrato, la empresa lo cita a una reunión para especificar sus necesidades, como se comenta a continuación.

Para utilizar este software, el usuario administrador debe abrir una pantalla principal, donde encontrará una descripción de “E-porra”, acompañada de un listado de las carreras que tiene registradas. El usuario tiene la opción de abrir, editar, terminar o borrar una carrera, esto último siempre que no tenga apuestas asociadas. Adicionalmente debe tener la opción de crear una nueva carrera con un nombre determinado. Crear una nueva carrera requiere indicar para cada competidor su nombre y la probabilidad que tiene de ganar la carrera (un valor entre 0 y 1) . La suma de las probabilidades de todos los competidores debe ser igual a 1 (esto es, el 100%). Cuando se termina una carrera se registra el ganador y se debe poder generar un reporte que indique cuánto se debe pagar a cada usuario que apostó al competidor ganador y qué ganancias o pérdidas tuvo el usuario administrador , también denominado “la casa” . Para calcular las ganancias de los apostadores y de la casa se utiliza el método que se describe más adelante.

También en la pantalla principal, el usuario podrá acceder a una lista de apostadores existentes en el sistema, y desde esta lista, podrá adicionar un nuevo apostador, editar su información o borrarlo si no tiene relación con alguna apuesta o carrera.

Cuando el usuario abre una carrera verá una pantalla de información de las apuestas asociadas a esta, mostrando por cada apuesta el valor, el nombre del apostador que la realizó y el competidor al que le apostó. Para una carrera, el usuario podrá incluir una o varias apuestas asociadas a un apostador de los existentes en el sistema. También debe tener opciones para editar o eliminar apuestas.

**Método para calcular las ganancias**

Los apostadores que no acertaron al ganador no obtienen ganancias alguna de su apuesta. Las ganancias de los apostadores que adivinaron el ganador se determinan a partir de la cuota. La cuota se calcula usando la siguiente fórmula:

![image](https://github.com/user-attachments/assets/ca0b92b0-6ed3-41b7-b4b6-251ecb2bbcab)


Donde la probabilidad es un valor entre 0 y 1 que representa la probabilidad de ganar del competidor. Para calcular la ganancia de un apostador se aplica la siguiente fórmula:

![image](https://github.com/user-attachments/assets/7834abd3-fc67-4cd3-9c83-108e359f09ca)


La ganancia de la casa corresponde a la suma de todas las apuestas menos el total pagado a los apostadores que acertaron el ganador por concepto de sus ganancias. Un valor negativo de ganancia de la casa indica que la casa debe colocar dinero adicional para cubrir el total a pagar en las apuestas ganadoras, es decir la casa pierde dinero.

**Tecnologías para el desarrollo**
La aplicación que se va a desarrollar es una aplicación muy sencilla, mono usuario y con interfaz de escritorio.

Las tecnologías que se utilizarán para desarrollar el proyecto son: Python como lenguaje de programación, GIT para el control de versiones, SQLite y SQLAlchemy para la base de datos. Para el desarrollo del proyecto se cuenta con la siguiente infraestructura:****

![image](https://github.com/user-attachments/assets/505d3ffc-007b-419f-8022-48c20051e567)
