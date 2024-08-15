Modelo Conceptual

![class-diagram (2)](https://github.com/user-attachments/assets/a68f6e6e-ddb2-4795-a749-dd057101123b)


Glosario de términos


| Concepto                | Descripción                                                                                                      | Observaciones                                                                                                                                                 |
|-------------------------|------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Carrera                 | Representa los eventos o carreras de cualquier tipo (caballos, fórmula 1, atletismo, etc) donde los competidores participan y los apostadores realizan apuestas.                                    | Puede estar marcada terminada o no                                                                          |
| Competidor              | Representa los participantes en una carrera, con una probabilidad asociada de ganar.                                             | La suma de las probabilidades en una carrera de todos los competidores debe ser igual a 1.                                                                     |
| Apostador               | Representa los usuarios que realizan apuestas en las carreras.                                                                    | Debe estar registrado por el administrador para poder hacer una apuesta.                                                                                               |
| Apuesta                 | Representa los registro de la cantidad de dinero que un apostador coloca en un competidor de una carrera.                       | La ganancia se calcula con base en la cuota del competidor. Las apuestas se pueden editar o eliminar si no se ha terminado la carrera.                         |
| Cuota                   | Factor utilizado para calcular las ganancias de los apostadores que aciertan el ganador de una carrera.          | La cuota se calcula como el inverso de la probabilidad del competidor ganador.                                                                                 |
| Ganancia de la casa      | Diferencia entre la suma total de las apuestas realizadas y el total pagado a los apostadores que ganaron.        | Un valor negativo indica pérdidas para la casa.                                                                                                                |
| Carrera-Competidor      | Relaciona los competidores con las carreras a las que pertenecen.                                                | Un competidor puede estar en varias carreras y una carrera tiene varios competidores.                                                                          |
| Carrera-Apuesta         | Relaciona las apuestas con las carreras en las que se realizan.                                                  | Una carrera puede tener varias apuestas asociadas.                                                                                                            |
| Apuesta-Competidor      | Relaciona las apuestas con los competidores en los que se apuesta.                                               | Una apuesta está asociada a un único competidor.                                                                                                               |
| Apuesta-Apostador       | Relaciona las apuestas con los apostadores que las realizan.                                                     | Un apostador puede realizar varias apuestas, pero una apuesta es única para un apostador y un competidor.                                                      |

