# Diego Hernández Delgado | Software Engineering Portfolio

This site collects the browser projects I built as a computer engineering student at ITAM, when I was just getting started in software development. [Visit the live portfolio](https://diegohuesos.github.io/).

## Featured demos

| Demo | What to try | Source |
| --- | --- | --- |
| [Watch-it](https://diegohuesos.github.io/projects/watch-it/index.html) | Open a watch category, select a watch, and confirm a simulated order. The demo accepts no payments. | [Storefront](projects/watch-it/index.html) · [Catalog](projects/watch-it/catalog.html) |
| [Canvas drawing](https://diegohuesos.github.io/projects/canvas/dibujo.html) | Enter a line count such as `20` and choose **crear** to draw a geometric pattern. | [Drawing demo](projects/canvas/dibujo.html) |
| [Villa Platzi](https://diegohuesos.github.io/projects/videoGame/villa.html) | Move the pig with the arrow keys. Select **Nuevo juego** to restart. | [Game](projects/videoGame/villa.html) |
| [To-do list](https://diegohuesos.github.io/projects/toDoList/index.html) | Type a task and press **Enter**, then use the checkmark to complete it or the trash icon to delete it. | [Task list](projects/toDoList/index.html) |

## Screenshots

### Watch-it

![Watch catalog showing four watches and the confirmed simulated order](docs/screenshots/watch-it.jpg)

### Canvas drawing

![Canvas drawing with 20 lines per side forming a red geometric pattern](docs/screenshots/canvas-drawing.jpg)

### Villa Platzi

![Villa Platzi game board with the pig, cows, score, and restart link](docs/screenshots/villa-platzi.jpg)

### To-do list

![To-do list showing one pending task and one completed task](docs/screenshots/to-do-list.jpg)

## Run locally

You need Python 3 to serve the files locally. From the root of the checkout, run the following command and open [the local preview](http://127.0.0.1:8000/).

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Press **Ctrl+C** in the terminal to stop the server. The portfolio and demos run from static files. Internet access is needed for externally hosted styles, icons, and scripts such as the to-do list’s jQuery dependency.

## How it’s built

The homepage and demos use HTML, CSS, and JavaScript. The drawing and game demos use the browser’s Canvas API. The to-do list uses jQuery for event handling and animations. GitHub Pages serves the site from the repository.

[Find me on LinkedIn](https://www.linkedin.com/in/diego-hd/).
