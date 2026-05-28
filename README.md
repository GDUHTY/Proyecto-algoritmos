# Proyecto-algoritmos
import java.util.Scanner;

public class SistemaInventario {

    // Arreglos paralelos para almacenar el inventario de productos [cite: 5]
    static String[] nombres = new String[100];
    static int[] cantidades = new int[100];
    static double[] precios = new double[100];
    static int totalProductos = 0;

    // Arreglos paralelos para almacenar el registro de las ventas [cite: 7]
    static String[] ventasNombres = new String[100];
    static int[] ventasCantidades = new int[100];
    static double[] ventasTotales = new double[100];
    static int totalVentas = 0;

    static Scanner scanner = new Scanner(System.in);

    public static void main(String[] args) {
        int opcion = 0;

        // Estructura de repetición para mantener el menú activo
        do {
            System.out.println("\nMenú Principal:");
            System.out.println("1. Ingresar nuevo producto");
            System.out.println("2. Realizar venta");
            System.out.println("3. Generar reporte de ventas");
            System.out.println("4. Generar reporte de stock");
            System.out.println("5. Salir");
            System.out.print("Seleccione una opción: ");

            // Validación básica para evitar que el programa falle si no se ingresa un número
            while (!scanner.hasNextInt()) {
                System.out.println("Por favor, ingrese un número válido.");
                scanner.next();
            }
            opcion = scanner.nextInt();
            scanner.nextLine(); // Limpiar el buffer

            // Estructura de decisión para el menú
            switch (opcion) {
                case 1:
                    ingresarProducto();
                    break;
                case 2:
                    realizarVenta();
                    break;
                case 3:
                    generarReporteVentas();
                    break;
                case 4:
                    generarReporteStock();
                    break;
                case 5:
                    System.out.println("Gracias por usar el sistema. ¡Hasta luego!");
                    break;
                default:
                    System.out.println("Opción inválida. Intente de nuevo.");
            }
        } while (opcion != 5);
    }

    /**
     * Método para registrar un nuevo producto en el sistema.
     * Almacena nombre, cantidad y precio, realizando validaciones[cite: 5, 8, 10].
     */
    public static void ingresarProducto() {
        if (totalProductos >= 100) {
            System.out.println("Error: Capacidad máxima de inventario alcanzada.");
            return;
        }

        System.out.print("Ingrese nombre del producto: ");
        String nombre = scanner.nextLine();

        // Validación para evitar cantidades negativas
        int cantidad = -1;
        while (cantidad < 0) {
            System.out.print("Ingrese cantidad disponible: ");
            if (scanner.hasNextInt()) {
                cantidad = scanner.nextInt();
                if (cantidad < 0) System.out.println("La cantidad no puede ser negativa.");
            } else {
                System.out.println("Ingrese un valor numérico entero.");
                scanner.next();
            }
        }

        // Validación para evitar precios negativos
        double precio = -1;
        while (precio < 0) {
            System.out.print("Ingrese precio por unidad: ");
            if (scanner.hasNextDouble()) {
                precio = scanner.nextDouble();
                if (precio < 0) System.out.println("El precio no puede ser negativo.");
            } else {
                System.out.println("Ingrese un valor numérico válido.");
                scanner.next();
            }
        }
        scanner.nextLine(); // Limpiar el buffer

        // Almacenar datos en los arreglos
        nombres[totalProductos] = nombre;
        cantidades[totalProductos] = cantidad;
        precios[totalProductos] = precio;
        totalProductos++;

        System.out.println("Producto '" + nombre + "' agregado exitosamente.");
    }
    /**
     * Método con parámetro y retorno para buscar un producto por su nombre[cite: 9, 10].
     * @param nombreBuscado El nombre del producto a buscar.
     * @return El índice del producto en los arreglos, o -1 si no existe.
     */
    public static int buscarProducto(String nombreBuscado) {
        for (int i = 0; i < totalProductos; i++) {
            if (nombres[i].equalsIgnoreCase(nombreBuscado)) {
                return i;
            }
        }
        return -1; // Producto inexistente
    }

    /**
     * Método para registrar una venta, calcular el total y actualizar el stock[cite: 6, 10].
     */
    public static void realizarVenta() {
        System.out.print("Ingrese nombre del producto a vender: ");
        String nombreVenta = scanner.nextLine();

        int indice = buscarProducto(nombreVenta);

        // Controlar que el producto exista
        if (indice != -1) {
            System.out.print("Ingrese cantidad a vender: ");
            int cantidadVenta = scanner.nextInt();
            scanner.nextLine();

            // Validar que la cantidad sea positiva y no supere el stock
            if (cantidadVenta > 0 && cantidadVenta <= cantidades[indice]) {
                cantidades[indice] -= cantidadVenta; // Actualizar stock disponible [cite: 6]
                double totalPagar = cantidadVenta * precios[indice]; // Calcular total [cite: 6]

                // Guardar la información en el reporte de ventas
                ventasNombres[totalVentas] = nombres[indice];
                ventasCantidades[totalVentas] = cantidadVenta;
                ventasTotales[totalVentas] = totalPagar;
                totalVentas++;

                // Formatear la salida para quitar decimales si no son necesarios
                System.out.println("Venta realizada. Total a pagar: " + String.format("%.0f", totalPagar));
            } else {
                System.out.println("Error: Cantidad inválida o stock insuficiente.");
            }
        } else {
            System.out.println("Error: Producto inexistente.");
        }
    }

    /**
     * Método para mostrar todas las ventas realizadas[cite: 7, 10].
     */
    public static void generarReporteVentas() {
        System.out.println("\nReporte de Ventas:");
        if (totalVentas == 0) {
            System.out.println("No se han realizado ventas aún.");
        } else {
            for (int i = 0; i < totalVentas; i++) {
                System.out.println("Producto: " + ventasNombres[i] +
                        ", Cantidad vendida: " + ventasCantidades[i] +
                        ", Total pagado: " + String.format("%.0f", ventasTotales[i]));
            }
        }
    }

    /**
     * Método para mostrar el stock restante de todos los productos[cite: 7, 10].
     */
    public static void generarReporteStock() {
        System.out.println("\nReporte de Stock:");
        if (totalProductos == 0) {
            System.out.println("No hay productos en el inventario.");
        } else {
            for (int i = 0; i < totalProductos; i++) {
                System.out.println("Producto: " + nombres[i] +
                        ", Cantidad disponible: " + cantidades[i]);
            }
        }
    }
}
