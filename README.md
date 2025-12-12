# Interactive Digital Whiteboard with Sticky Notes

A Flutter-based whiteboard app that lets you create, drag, and customize sticky notes on a digital canvas. Perfect for brainstorming, task management, and visual organization.

## Why This Repository

This project offers a lightweight, intuitive way to organize thoughts, tasks, or ideas without complex setup. It's designed for users who want a quick, visual way to jot down and arrange notes on a digital whiteboard.

## Background

This solution is ideal for scenarios where users need a simple, visual way to organize information—such as brainstorming sessions, task planning, or collaborative whiteboarding. The app emphasizes simplicity and ease of use, making it accessible for both personal and team use.

## Use Cases

- **Brainstorming**: Quickly add and rearrange sticky notes to visualize ideas.
- **Task Management**: Use sticky notes to represent tasks and drag them to prioritize.
- **Collaboration**: Share the whiteboard in real-time (if extended with backend support).
- **Education**: Teachers or students can use it for visual note-taking or mind mapping.

## Quick Start

1. Ensure you have [Flutter](https://flutter.dev/docs/get-started/install) installed.
2. Clone this repository:
   ```sh
   git clone https://github.com/yourusername/whiteboard-stickynote.git
   cd whiteboard-stickynote
   ```
3. Run the app:
   ```sh
   flutter run
   ```

## Installation

### Prerequisites
- Flutter SDK (latest stable version)
- Dart SDK (bundled with Flutter)
- Android Studio / Xcode (for mobile development)
- VS Code or any IDE with Flutter support (recommended)

### Steps
1. Install Flutter by following the [official guide](https://flutter.dev/docs/get-started/install).
2. Clone this repository:
   ```sh
   git clone https://github.com/yourusername/whiteboard-stickynote.git
   ```
3. Navigate to the project directory:
   ```sh
   cd whiteboard-stickynote
   ```
4. Fetch dependencies:
   ```sh
   flutter pub get
   ```
5. Run the app on your preferred device:
   ```sh
   flutter run -d <device_id>
   ```
   Replace `<device_id>` with your target device (e.g., `chrome`, `android`, or `ios`).

## Usage

### Creating Sticky Notes
- Tap anywhere on the whiteboard to create a new sticky note.
- Customize the note by adding text or changing its color.

### Moving Sticky Notes
- Drag and drop notes to rearrange them on the whiteboard.

### Customizing Notes
- Adjust the size and color of notes using the available options.

## Development Progress

### Current Features
- ✅ Basic sticky note creation and placement.
- ✅ Drag-and-drop functionality for rearranging notes.
- ✅ Customizable note colors and sizes.
- ✅ Responsive design for different screen sizes.

### What This Repository Does Not Yet Solve
- ❌ Real-time collaboration (multi-user support).
- ❌ Persistence (saving/loading notes between sessions).
- ❌ Advanced styling options (e.g., fonts, images in notes).
- ❌ Exporting the whiteboard as an image or PDF.

## Contributing

Contributions are welcome! Here’s how you can help:

1. **Fork the repository** and create a new branch for your feature or bug fix.
2. **Submit a pull request** with a clear description of your changes.
3. **Open an issue** if you encounter bugs or have feature requests.

### Development Workflow
1. Run the app in development mode:
   ```sh
   flutter run
   ```
2. Test your changes thoroughly.
3. Ensure code formatting and linting pass:
   ```sh
   flutter format .
   flutter analyze
   ```

## License

This project is licensed under the [Apache License 2.0](LICENSE). See the `LICENSE` file for details.
