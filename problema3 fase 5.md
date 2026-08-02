# Programa-python-FASE5
Programa de python el cual gestiona el inventario, identifica productos con bajo stock y me ayuda a calcular la  cantidad nesesaria para hacer el reporte de pedidos que se nesecitan.
# Resolucion del problema 3 FASE 5
# NOMBRE: PEDRO LUIS LEON RIVERA
# GRUPO: 213022_30
# PROGRAMA: INGENIERIA DE SISTEMAS
# CODIGO FUENTE: AUTORIA PROPIA
# Matriz con la informacion de inventarios
inventario = [["A001", "Teclado", 8, 10],["A002", "Mouse", 15, 10],["A003", "Monitor", 4, 8,],
              ["A004", "Impresora", 5, 8],["A005", "Parlantes", 20, 15]]
# Función para determinar la cantidad que se debe pedir
def calcular_pedido(stock_actual, stock_minimo):
    cantidad = 0
    if stock_actual < stock_minimo:
        cantidad = stock_minimo - stock_actual
    return cantidad
print("=" * 45)
print("      REPORTE DE PEDIDOS")
print("=" * 45)
for producto in inventario:
    codigo = producto[0]
    nombre = producto[1]
    stock_actual = producto[2]
    stock_minimo = producto[3]
    pedido = calcular_pedido(stock_actual, stock_minimo)
    print("Código del Producto:",codigo)
    print("nombre del Producto:", nombre)
    print("Stock actual:", stock_actual)
    print("Stock mínimo requerido:", stock_minimo)
    print("Cantidad exacta solicitada:", pedido)
print("Proceso terminado.")
