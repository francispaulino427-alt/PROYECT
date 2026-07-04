"""Mini sistema de biblioteca"""

class Libro:
    def __init__(self, titulo, autor, paginas, disponible):
        self.titulo = titulo
        self.autor = autor
        self.paginas = paginas
        self.disponible = disponible

    def __repr__(self):
        estado = "disponible" if self.disponible else "no disponible"
        return f'"{self.titulo}" - {self.autor} ({self.paginas} págs., {estado})'


# Datos de ejemplo
libros = [
    Libro("Cien años de soledad", "García Márquez", 471, True),
    Libro("Don Quijote", "Cervantes", 863, False),
    Libro("El principito", "Saint-Exupéry", 96, True),
    Libro("1984", "George Orwell", 328, True),
]

categorias = {"Ficción", "Ciencia", "Historia", "Poesía"}


# Mostrar todo
print("=== LIBROS ===")
for libro in libros:
    print(libro)

print("\n=== CATEGORÍAS ===")
for cat in categorias:
    print(cat)

print(f"\nTotal de libros: {len(libros)}")
print(f"Categorías disponibles: {len(categorias)}")
