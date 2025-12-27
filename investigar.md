from utils import cargar_config could not resolve

with open("./data/usuarios.csv", newline="") as file:
        reader = csv.DictReader(file)
        admin = next(reader)

 with open("data/cursos.csv", "a", newline="") as file:
        writer = csv.writer(file)
        writer.writerow([None, nombre, cupo, "ABIERTO"])


Un curso no puede superar su cupo máximo
Si el cupo se completa, el curso pasa a estado CERRADO.
ojo el archivo cuando le das un maximo de 3, le puedes agregar hasta 4 o mas personas, nunca se cierra

no esta la opcion de Exportación de reportes por mes y año.

comprender mas que todo
inscripciones
utils

actualizar la informacion de un usuario ya registrado
