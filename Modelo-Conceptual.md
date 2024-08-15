Modelo Conceptual

![class-diagram (1)](https://github.com/user-attachments/assets/be62061b-fc7e-4db3-9d62-5daa83230696)

Glosario de términos

| # | Concepto           | Descripción                                                                                                      | Observaciones                                                                                                                                                 |
|--------------------|------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|

|1 | UsuarioAdministrador| Usuario general único gestiona las carreras, apostadores, y apuestas.                           | No autenticación                                                                                                                     |2 |
|3 | Carrera            | Evento donde los competidores participan y los apostadores realizan apuestas.                                    | Puede estar activa o terminada. Se requiere un nombre único y la fecha de la carrera.                                                                          |
|4 | Competidor         | Participante en una carrera, con una probabilidad asociada de ganar.                                             | La suma de las probabilidades de todos los competidores en una carrera debe ser igual a 1.                                                                     |
|5 | Apostador          | Persona que realiza apuestas en las carreras.                                                                    | Debe estar registrado en el sistema antes de realizar apuestas.                                                                                               |
|6 | Apuesta            | Registro de la cantidad de dinero que un apostador coloca en un competidor de una carrera.                       | La ganancia se calcula con base en la cuota del competidor. Las apuestas se pueden editar o eliminar si no se ha terminado la carrera.                         |
|7 | Cuota              | Factor utilizado para calcular las ganancias de los apostadores que aciertan el ganador de una carrera.          | La cuota se calcula como el inverso de la probabilidad del competidor ganador.                                                                                 |
|8 | Ganancia de la casa| Diferencia entre la suma total de las apuestas realizadas y el total pagado a los apostadores que ganaron.        | Un valor negativo indica pérdidas para la casa.                                                                                                                |

