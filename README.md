# -programa-python
Fase 5 - Evaluación Final POA
Python
# ==============================================================================
# Curso: Fundamentos de Programación (213022) - UNAD
# Actividad: Fase 5 - Evaluación Final POA
# Problema 2: Cálculo de promociones en el menú de un restaurante
# ==============================================================================

def calcular_precio_final(categoria, precio_base, categoria_objetivo, umbral_precio):
    """
    Calcula el precio final de un producto aplicando un 15 % de descuento
    si pertenece a la categoría objetivo y supera el umbral de precio base.
    """
    PORCENTAJE_DESCUENTO = 0.15

    # Evaluación de ambas condiciones simultáneamente (operador lógico 'and')
    if categoria.lower() == categoria_objetivo.lower() and precio_base > umbral_precio:
        descuento = precio_base * PORCENTAJE_DESCUENTO
        precio_final = precio_base - descuento
    else:
        precio_final = precio_base

    return precio_final


def procesar_menu(menu, categoria_objetivo, umbral_precio):
    """
    Recorre la matriz del menú, invoca la función de cálculo para cada producto
    y muestra los resultados en consola.
    """
    print("=" * 68)
    print(f"REPORTE DE PROMOCIONES DEL RESTAURANTE")
    print(f"Condición: 15% de descuento en '{categoria_objetivo}' mayores a ${umbral_precio:,.0f}")
    print("=" * 68)
    print(f"{'PRODUCTO':<25} | {'PRECIO BASE':>15} | {'PRECIO FINAL':>15}")
    print("-" * 68)

    # Estructura repetitiva para recorrer cada fila (producto) de la matriz
    for producto in menu:
        nombre = producto[0]
        categoria = producto[1]
        precio_base = producto[2]

        # Llamado al módulo que calcula el precio final
        precio_final = calcular_precio_final(
            categoria, precio_base, categoria_objetivo, umbral_precio
        )

        # Salida formateada
        print(f"{nombre:<25} | ${precio_base:>14,.0f} | ${precio_final:>14,.0f}")

    print("=" * 68)


def main():
    # 1. Matriz del menú: [Nombre del producto, Categoría, Precio base]
    # Contiene 7 productos de diferentes categorías (cumple requisito >= 6)
    menu_restaurante = [
        ["Bandeja Paisa", "Platos Fuertes", 38000],
        ["Churrasco Argentino", "Platos Fuertes", 45000],
        ["Ajiaco Santafereño", "Platos Fuertes", 28000],
        ["Limonada de Coco", "Bebidas", 12000],
        ["Jugo Natural en Agua", "Bebidas", 7000],
        ["Tiramisú", "Postres", 16000],
        ["Empanadas (x3)", "Entradas", 10000]
    ]

    # 2. Definición de reglas de negocio para la promoción
    categoria_objetivo = "Platos Fuertes"
    umbral_precio = 30000

    # 3. Ejecución del proceso principal
    procesar_menu(menu_restaurante, categoria_objetivo, umbral_precio)


# Punto de entrada del programa
if __name__ == "__main__":
    main()

