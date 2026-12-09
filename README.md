# Diego Hernández Delgado | Software Engineering Portfolio

This site collects the browser projects I built as a computer engineering student at ITAM, when I was just getting started in software development. [Visit the live portfolio](https://diegohuesos.github.io/).

## Featured demos

| Demo | What to try | Source |
| --- | --- | --- |
| [Watch-it](https://diegohuesos.github.io/projects/watch-it/index.html) | Open a watch category, select a watch, and confirm a simulated order. The demo accepts no payments. | [Storefront](projects/watch-it/index.html) · [Catalog](projects/watch-it/catalog.html) |
| [Canvas drawing](https://diegohuesos.github.io/projects/canvas/dibujo.html) | Enter a line count such as `20` and choose **crear** to draw a geometric pattern. | [Drawing demo](projects/canvas/dibujo.html) |
| [Villa Platzi](https://diegohuesos.github.io/projects/videoGame/villa.html) | Move the pig with the arrow keys. Select **Nuevo juego** to restart. | [Game](projects/videoGame/villa.html) |
| [To-do list](https://diegohuesos.github.io/projects/toDoList/index.html) | Type a task and press **Enter**, then use the checkmark to complete it or the trash icon to delete it. | [Task list](projects/toDoList/index.html) |
| [Animated login](https://diegohuesos.github.io/projects/animatedLogin/log.html) | Focus the username or password field to see the input animation. | [Login form](projects/animatedLogin/log.html) |
| [ID card generator](https://diegohuesos.github.io/projects/idRandom/id.html) | Click **Generar ID** to add a card, or click its **X** to remove it. | [Card generator](projects/idRandom/id.html) |
| [Pyramid generator](https://diegohuesos.github.io/projects/pyramid/pyramid.html) | Enter a base size such as `20` and click **Generate**. | [Pyramid generator](projects/pyramid/pyramid.html) |
| [ATM simulator](https://diegohuesos.github.io/projects/cajero/atm.html) | Enter a sample amount such as `60` and click **Extraer** to see the denominations. | [ATM simulator](projects/cajero/atm.html) |
| [Animated 3D cube](https://diegohuesos.github.io/projects/cubeAnimation/example1.html) | Watch the blue cube rotate. | [Three.js demo](projects/cubeAnimation/example1.html) |
| [Keyboard drawing](https://diegohuesos.github.io/projects/teclas/flechas.html) | Use the arrow keys to draw a line on the canvas. | [Drawing demo](projects/teclas/flechas.html) |
| [Light switch](https://diegohuesos.github.io/projects/light/light.html) | Click **On** and **Off** to change the bulb image. | [Light switch](projects/light/light.html) |
| [La Leyenda de Tifis](https://diegohuesos.github.io/projects/zelda/tifis.html) | Use the arrow keys to move Diana across the map. | [Game](projects/zelda/tifis.html) |

## Screenshots

### Portfolio project grid

![Portfolio project grid with the tile game, 3D cube, and canvas drawing](docs/screenshots/portfolio-project-grid.png)

### Watch-it

![Watch-it storefront with the Abstract and Wooden watch categories](docs/screenshots/watch-it-storefront.png)

![Watch catalog showing four watches and the confirmed simulated order](docs/screenshots/watch-it.jpg)

### Animated login

![Animated login form with username and password fields](docs/screenshots/animated-login.png)

### ID card generator

![Eight generated ID cards with individual remove buttons](docs/screenshots/id-card-generator.png)

### To-do list

![To-do list with two pending tasks and one completed task](docs/screenshots/to-do-list-example.png)

### Pyramid generator

![Generated pyramid with a base size of 20](docs/screenshots/pyramid-generator.png)

### ATM simulator

![ATM preview showing a 60-peso withdrawal as a 50-peso bill and 10-peso coin](docs/screenshots/atm-simulator.png)

### Canvas drawing

![Canvas drawing with 20 lines per side forming a red geometric pattern](docs/screenshots/canvas-drawing.jpg)

### Villa Platzi

![Villa Platzi game board with the pig, cows, score, and restart link](docs/screenshots/villa-platzi.jpg)

### Animated 3D cube

![Blue Three.js cube on a black background](docs/screenshots/three-js-cube.jpg)

### Keyboard drawing

![Blue line drawn on a canvas with the arrow keys](docs/screenshots/keyboard-drawing.jpg)

### Light switch

![Lit bulb between the On and Off controls](docs/screenshots/light-switch.jpg)

### La Leyenda de Tifis

![Diana and Liz on the tile map](docs/screenshots/legend-of-tifis.jpg)

## Run locally

You need Python 3 to serve the files locally. From the root of the checkout, run the following command and open [the local preview](http://127.0.0.1:8000/).

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Press **Ctrl+C** in the terminal to stop the server. The portfolio and demos run from static files. Internet access is needed for externally hosted styles, icons, and scripts such as the to-do list’s jQuery dependency.

## How it’s built

The homepage and demos use HTML, CSS, and JavaScript. The drawing and game demos use the browser’s Canvas API. The to-do list uses jQuery for event handling and animations. GitHub Pages serves the site from the repository.

[Find me on LinkedIn](https://www.linkedin.com/in/diego-hd/).
