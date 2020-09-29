Welcome to the Evidencia_Computacion_Java wiki!

En esta evidencia ese trabajaron conceptos de POO y Herencia, así como manejo de archivos y el uso de la interfaz de Map

El programa al inicializar crea dos archivos, uno para los datos de los doctores y otro para los datos de los pacientes

el menú principal despliega 3 opciones

La opción 1 es dar de alta


La opción 2 es agendar una cita

y la opción 0 es salir del programa

cuando se selecciona 1 se despliega aun sub menú para seleccionar doctor o paciente, respectivamente solicita los datos  como
-nombre
-apellido
-edad
-genero
y dependiendo si es doctor solicita
-Id
-Especialidad
y si es paciente solicita su 
-NSS

se almacenan esos datos en forma de objetos y los guarda en un Hashmap

en el menú principal se solicita el nss del paciente y se da opción de día
lunes, martes, miercoles, jueves y viernes.
hora
8,9,10,11,12,13,14,15,16,17
minuto
0,30
y por ultimo introducir el Id del doctor con quien se desea la consulta.

Nota: Es importante escribir de la misma manera como se despliega para evitar diferencia ya qe esto ayuda a generar una clase para revisar la disponibilidad del doctor en la hora, día y minuto seleccionados.

