📚 Proyecto: Scraping de Catálogos de Libros Infantiles (Multi-Fuente)
📖 Descripción del Proyecto
Este proyecto es un ejercicio práctico de Web Scraping desarrollado en Python. Su objetivo es rastrear una o varias páginas web de venta de libros, enfocándose en la extracción de datos estructurados (título, precio y disponibilidad) de la categoría de libros infantiles o de ficción para jóvenes, y consolidar todos los resultados en un único archivo de salida.

El script principal (scraper.py) ha sido diseñado con una función de paginación automática para garantizar que se recorran todas las páginas del catálogo, obteniendo así el conjunto completo de datos.

🎯 Objetivos de Aprendizaje
Dominar la librería requests para realizar peticiones HTTP.

Implementar BeautifulSoup para el análisis (parseo) del código HTML.

Desarrollar la lógica de paginación para rastrear sitios web con múltiples páginas de resultados.

Aplicar buenas prácticas de web scraping (manejo de excepciones y pausas).

Estructurar los datos extraídos en un formato limpio (CSV).

🛠️ Tecnologías Utilizadas
Lenguaje: Python 3.x

Librería HTTP: requests

Librería de Parseo: BeautifulSoup4

Manejo de Archivos: Módulo csv y os (para construcción de URLs)
