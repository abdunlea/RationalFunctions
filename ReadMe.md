Rational Function Explorer
An interactive web application for exploring rational functions by manipulating their key graphical features.

Features
Interactive Graphing: Visualize rational functions in real-time
Draggable Features: Move x-intercepts, vertical asymptotes, and holes horizontally
Two-Way Editing:
Modify the graph → equation updates automatically
Delete factors from equation → graph updates automatically
Factored Form Display: Always shows the function in factored form with corresponding factors
Add/Delete Features: Easily add or remove x-intercepts, asymptotes, and holes
Undo Functionality: Revert changes with the undo button (up to 20 steps)
Technologies
Vanilla JavaScript (ES6 Modules): No frameworks or libraries required
HTML5 Canvas: For high-performance graph rendering
CSS3: Modern, responsive styling with gradients and animations
Project Structure
rational-function-explorer/ ├── index.html # Main HTML structure ├── css/ │ └── styles.css # All styling ├── js/ │ ├── config.js # Configuration constants │ ├── state.js # Application state management │ ├── coordinateSystem.js # Coordinate transformations │ ├── functionEvaluator.js # Mathematical function evaluation │ ├── renderer.js # Canvas drawing operations │ ├── eventHandlers.js # Mouse event handling │ ├── featureManager.js # Feature add/delete logic │ ├── equationDisplay.js # Equation HTML generation │ └── main.js # Application initialization └── README.md

Setup
Option 1: Direct Browser Open
Clone or download this repository
Open index.html in any modern web browser
Start exploring!
Option 2: VS Code with Live Server
Open the project folder in VS Code
Install the "Live Server" extension by Ritwick Dey
Right-click index.html and select "Open with Live Server"
Changes will auto-refresh in your browser
How to Use
Add Features: Click the buttons to add x-intercepts, vertical asymptotes, or holes
Move Features: Click and drag any feature horizontally on the graph
Delete from Equation: Hover over any factor in the equation and click the × button
Delete from Graph:
Click "Select & Delete Mode: OFF" to turn it on
Click a feature on the graph
Click "Delete This Feature"
Undo: Click the ↶ Undo button to revert the last change
Clear All: Remove all features and start fresh
Code Architecture
Separation of Concerns
State Management (state.js): Single source of truth for all app data
Rendering (renderer.js): All canvas drawing isolated in one place
Event Handling (eventHandlers.js): User interaction logic
Business Logic (featureManager.js, functionEvaluator.js): Core functionality
Benefits
Maintainable: Each file has one clear responsibility
Testable: Classes can be unit tested independently
Scalable: Easy to add new features without breaking existing code
Readable: Clear naming and organization
Browser Compatibility
Works in all modern browsers:

Chrome/Edge (latest)
Firefox (latest)
Safari (latest)
Future Enhancements
Export graph as image
Horizontal asymptotes
Adjustable scaling factor
Multiplicity for zeros and poles
Grid zoom/pan functionality
Save/load function configurations
License
MIT License - Feel free to use this project for educational purposes!

Author
Created as an educational tool for exploring rational functions.