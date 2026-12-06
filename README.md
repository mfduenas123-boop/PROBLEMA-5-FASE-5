# PROBLEMA-5-FASE-5
Problema 5. El objetivo de este ejercicio es registrar las horas trabajadas por un equipo de 4 personas de lunes a viernes, calcular el total de horas semanales de cada una y clasificar su jornada laboral. Si superan las 40 horas semanales, se clasifican como Sobretiempo; si son 40 horas o menos, quedan como Horario estándar."
# Matriz: [Nombre y apellido, Lunes, Martes, Miércoles, Jueves, Viernes]
horas_semanales = [
    ["Ana García", 8, 8, 9, 8, 8],       # Total: 41 -> Sobretiempo
    ["Carlos Pérez", 8, 8, 8, 8, 8],    # Total: 40 -> Horario estándar
    ["Sofía López", 7, 8, 8, 7, 6],     # Total: 36 -> Horario estándar
    ["Luis Mendoza", 9, 9, 8, 9, 8],    # Total: 43 -> Sobretiempo
]


def calcular_y_clasificar(matriz, umbral=40):
    """
    Calcula el total de horas semanales por persona y clasifica su jornada.
    Retorna una lista de diccionarios con los resultados.
    """
    resultados = []

    for fila in matriz:
        nombre = fila[0]
        horas_dias = fila[1:]
        total_horas = sum(horas_dias)

        if total_horas > umbral:
            clasificacion = "Sobretiempo"
        else:
            clasificacion = "Horario estándar"

        resultados.append({
            "nombre": nombre,
            "total_horas": total_horas,
            "clasificacion": clasificacion,
        })

    return resultados


def mostrar_reporte(resultados):
    print(f"{'Nombre':<20} {'Total Horas':<14} {'Clasificación'}")
    print("-" * 52)
    for item in resultados:
        print(f"{item['nombre']:<20} {item['total_horas']:<14} {item['clasificacion']}")


if __name__ == "__main__":
    reporte = calcular_y_clasificar(horas_semanales)
    mostrar_reporte(reporte)
