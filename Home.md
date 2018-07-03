1.	CASO DE USO: REALIZAR MANTENIMIENTO DE SALA

2.	DESCRIPCIÓN BREVE: Permite la apertura, cierre y modificación de las salas de aprendizaje. Puede agregar y eliminar estudiantes, ejercicios y repasos.

3.	PRECONDICIONES: Haber iniciado sesión como usuario facilitador.

4.	FLUJOS:
4.1	FLUJO BÁSICO:
4.1.1	El usuario selecciona la opción Mantenimiento de la barra de menú
4.1.2	El sistema despliega la pantalla  Mantenimiento_Sala 
4.1.2.1	Si el usuario desea agregar una sala, presiona el botón con el símbolo  “+”, en la parte inferior derecha
4.1.2.1.1	El sistema ejecuta el Flujo Alterno Agregar Sala (FA1)
4.1.2.2	Si el usuario desea modificar una sala, la selecciona dando clic sobre ella
4.1.2.2.1	El sistema ejecuta el Flujo Alterno Modificar Sala (FA2)
4.1.2.3	Si el usuario desea eliminar una sala, presiona el botón con el símbolo de un bote de basura
4.1.2.3.1	El sistema ejecuta el Flujo Alterno Eliminar Sala (FA3)
4.2	FLUJOS ALTERNOS:
4.2.1	Flujo Alterno Agregar Sala (FA1)
4.2.1.1	El sistema despliega la ventana Agregar_Sala
4.2.1.2	El usuario llena los campos y presiona el botón Crear
4.2.1.2.1	Si la entrada de datos no cumple con las regulaciones, se ejecuta el Flujo de Excepción Datos Ingresados No Cumplen (FE1)
4.2.1.3	El sistema despliega la pantalla Contruir_Sala
4.2.1.3.1	Si el usuario desea ingresar a la sección de ejercicios presiona el botón: Ejercicios
4.2.1.3.1.1	El sistema ejecuta el CASO DE USO: MANTENIMIENTO DE EJERCICIOS
4.2.1.3.2	Si el usuario desea ingresar a la sección de estudiantes, presiona el botón: Estudiantes
4.2.1.3.2.1	El sistema despliega la pantalla: Sala_estudiantes
4.2.1.3.2.1.1	El usuario escoge el usuario estudiante que desea agregar y presiona Agregar
4.2.1.3.2.1.2	El sistema retorna al punto 4.2.1.3.1
4.2.1.3.2.2	
4.3	FLUJOS DE EXCEPCIÓN:

