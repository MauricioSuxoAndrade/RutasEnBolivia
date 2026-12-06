# Rutas más cortas en Bolivia

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![MapLibre](https://img.shields.io/badge/MapLibre-396CB2?style=flat-square&logo=maplibre&logoColor=white)

Visualizador que anima cómo distintos algoritmos exploran las calles reales hasta encontrar un camino.

### [Probar la aplicación](https://mauriciosuxoandrade.github.io/RutasEnBolivia/)

![Búsqueda de una ruta en La Paz](docs/rutas.gif)

## Cómo se usa
1. Clic izquierdo: punto de partida.
2. Clic derecho dentro del círculo: destino.
3. Botón de reproducir: se anima la búsqueda.
4. En ajustes se cambia el algoritmo, el radio, la velocidad y los colores.

## Algoritmos
| Algoritmo | Idea | ¿Garantiza el camino más corto? |
|---|---|---|
| Dijkstra | Explora en orden de distancia desde el origen | Sí |
| A* | Dijkstra guiado por la distancia estimada al destino | Sí, con una estimación admisible |
| Greedy | Avanza hacia lo que parece más cercano al destino | No |
| Bidireccional | Busca a la vez desde el origen y el destino | Depende del criterio de parada |

Las calles se obtienen de OpenStreetMap mediante la API Overpass. Si ese servidor está saturado, conviene reducir el radio o reintentar.

## Origen y créditos
Adaptación de [honzaap/Pathfinding](https://github.com/honzaap/Pathfinding), de Jan Pánek, con licencia MIT. Los algoritmos, la animación y la mayor parte del código son del proyecto original.

Nuestra adaptación, hecha para un curso de la universidad:
- Mapa centrado en La Paz y lista de ciudades de Bolivia.
- Textos de la interfaz en español.
- Interfaz simplificada.

## Cómo ejecutarlo
```bash
npm install
npm run dev
```

## Equipo
- Mauricio Alejandro Suxo Andrade (jefe de grupo)
- Rudy Luis Mamani Choque
- Ronaldo Elvin Yupanqui Salinas
- Alvin Akin Mamani Maldonado
- Lucas Gustavo Calderón Canaviri
- Fabricio Emanuel Martinez Condorena
