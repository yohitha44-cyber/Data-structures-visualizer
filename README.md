# DS Studio — Data Structure Visualizer

An interactive, browser-based learning environment for exploring common data structures and algorithms. Built with plain HTML, CSS and JavaScript.

## Features

- Array: insert, delete, linear search and bubble sort
- Singly linked list: insert at head, delete by value and reverse
- Stack: push, pop and peek
- Queue: enqueue, dequeue and front
- Binary Search Tree: insert, search, inorder traversal and delete
- Min Heap: insert, extract minimum and peek
- Hash Table: set, get and delete using separate chaining
- Graph: BFS and DFS traversal
- Step playback controls, adjustable speed, execution trace and session statistics
- Responsive dark dashboard

## Run locally

1. Extract the ZIP file.
2. Open the `DataStructureVisualizer` folder in VS Code.
3. Open `index.html` in a browser, or use the **Live Server** extension in VS Code.
4. No build step, package installation, backend or database server is required.

## Deploy to GitHub Pages

1. Create a new GitHub repository.
2. Upload the contents of this folder (make sure `index.html` is at the repository root).
3. Open **Settings → Pages** in the repository.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. Wait for GitHub Pages to publish the site.

## Project structure

```text
DataStructureVisualizer/
├── index.html
├── README.md
├── css/
│   └── style.css
└── js/
    └── app.js
```

## Notes and limitations

- This is an educational visualization tool, not a production data-structure library.
- The BST is not self-balancing, so its worst-case height can become linear.
- The queue is represented with a JavaScript array for clarity; a production implementation could use a circular buffer.
- The graph demo uses a fixed sample graph with five vertices.
- Complexity labels are typical theoretical costs; actual behavior depends on input and implementation.
- Google Fonts are loaded from a CDN when internet access is available. The app still works without them using fallback fonts.

## Suggested future enhancements

- AVL and Red-Black trees
- Dijkstra, Prim and Kruskal algorithms
- Circular queue and doubly linked list
- Algorithm comparison charts
- User-created graph nodes and edges
- Quiz mode and LocalStorage learning progress
