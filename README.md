# Calculadora-de-IMS

A punto de concluir el primer módulo del curso de "Fundamentos de Python", puedo decir que este bootcamp me ha permitido comprender este lenguaje de programación de una manera más sencilla, pues antes ya había trabajado con otros programas como C# que si bien es muy sencillo, Python es mucho más intuitivo. El hecho de que los profesores mostraran que este campo es más práctico que teórico me ha permitido ver como puedo mejorar.

El objetivo del siguiente código es capturar los datos requeridos, para finalmente desplegarlos en pantalla junto con el IMS (Índice de Masa Corporal).
Con el fin de llevar a cabo dicho objetivo, decidí definir cada dato cómo una variable independiente y capturar los datos obtenidos a traves de un input. Y puesto que ningun campo podía quedarse sin contestar, ni tampoco se podian recibir datos de tipo incorrecto -o en su defecto irrealistas-, me aseguré de que esto no sucediera usando la estructura de control while.


A continuación el código completo:
print("******************************************************************************************")
print("********************Calculadora de Índice de Masa Corporal (IMC)**************************")
print("******************************************************************************************")


#Comienza recopilando los datos del usuario con validaciones
nombre= input("Ingrese su nombre por favor: ")
while not nombre.isalpha():
    print("Error: Este campo es obligatorio. El nombre solo debe contener letras. Inténtelo de nuevo.")
    nombre= input("Ingrese su nombre por favor: ")

apellido_paterno= input("Ingrese su apellido paterno: ")
while not apellido_paterno.isalpha():
    print("Error: Este campo es obligatorio. El apellido paterno solo debe contener letras. Inténtelo de nuevo.")
    apellido_paterno= input("Ingrese su apellido paterno: ")

apellido_materno= str(input("Ingrese su apellido materno: "))
while not apellido_materno.isalpha():
    print("Error: Este campo es obligatorio. El apellido materno solo debe contener letras. Inténtelo de nuevo.")
    apellido_materno= input("Ingrese su apellido materno: ")

edad= int(input ("Ingrese su edad: "))
while edad <=0 or edad >120:
    print("Error: La edad debe ser un número positivo y realista. Inténtelo de nuevo.")
    edad= int(input ("Ingrese su edad: "))

peso= float(input("Ingrese su peso en kg: "))
while peso <=0 or peso >500:
    print("Error: El peso debe ser un número positivo y realista. Inténtelo de nuevo.")
    peso= float(input("Ingrese su peso en kg: "))

estatura= float(input("Ingrese su estatura en metros (por ejemplo, 1.75): "))
while estatura <=0 or estatura >3:
    print("Error: La estatura debe ser un número positivo y realista. Inténtelo de nuevo.")
    estatura= float(input("Ingrese su estatura en metros (por ejemplo, 1.75): "))

#Los datos han sido recopilados correctamente, ahora se muestran los resultados
print ("\n-----Resultados-----")
print("Nombre: " + nombre)
print("Apellido paterno: " + apellido_paterno)
print("Apellido materno: " + apellido_materno)
print("Tiene " + str(edad) + " años")
print("Su peso es de: " + str(peso) + " kg")
print("Su estatura es de: " + str(estatura) + " metros")

#Cálculo del IMC
IMC= round(peso/(estatura**2),2)
print("Su índice de masa corporal (IMC) es: " + str(IMC))
