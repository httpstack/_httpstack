# _HTTPStack: Dev Version

This is the development branch of HTTPStack, an intermediate-level, non-framework PHP application for simplifying HTTP requests and API testing. The project is built from the ground up to provide a robust and extensible solution for API interaction.
Project Status: Development

This version is under active development. It may be unstable and should not be used in a production environment.
About This Project

HTTPStack is built on a custom LAMP stack without the use of any external frameworks. The application follows the Model-View-Controller (MVC) architectural pattern, with all core logic written in Object-Oriented Programming (OOP) principles. A Dependency Injection (DI) container is used to manage and provide services to all controllers, ensuring a clean and testable codebase.

The front-end templating engine relies extensively on the DOMDocument PHP extension for dynamic content generation, while the UI/UX is styled using Bootstrap CSS and Boxicons for a modern, responsive design.
Getting Started
Prerequisites

To run and develop this project, you will need a LAMP (Linux, Apache, MariaDB, PHP) stack with the following specific versions:

    OS: Linux Lite

    Web Server: Apache2

    Database: MariaDB

    PHP: v8.0 or higher

You will also need the following tools for an optimal development experience:

    IDE: Visual Studio Code (VS Code)

    VS Code Extensions:

        Gemini: For AI-assisted code generation and analysis.

        Code Runner: To easily run code snippets.

        Database Client: To manage your MariaDB database directly from the editor.

        REST Client: To test API endpoints.

    SFTP Client: Configured for "upload on save" to seamlessly deploy changes to the server.

Installation

    Clone the repository:

    git clone [https://github.com/your-username/httpstack.git](https://github.com/your-username/httpstack.git)

    Set up your Apache virtual host: Configure your Apache server to point to the public or root directory of the cloned project.

    Create your MariaDB database: Create a new database and import the schema from the provided .sql file (if available).

    Configure SFTP: Set up your SFTP client in VS Code to automatically upload changes to your Linux Lite server upon saving a file.

Running the Project

Once the Apache server is configured and running, simply navigate to the project's URL in your web browser. The application will be ready to use.
Architecture & Technologies

    Back-End:

        Core Language: PHP 8

        Architecture: MVC (Model-View-Controller)

        Design Pattern: OOP (Object-Oriented Programming)

        Service Management: Dependency Injection (DI) container

        Database: MariaDB

    Front-End:

        Template Engine: Custom, built using the DOMDocument PHP extension.

        Styling: Bootstrap CSS (custom responsive breakpoints similar to Bootstrap's)

        Icons: Boxicons

        UI/UX Logic: Bootstrap JavaScript for features like responsive menu handling.

Known Issues & Incomplete Features

    [List known bugs or incomplete features here. For example: "The request history feature is not yet persistent."]

    [Add any other relevant warnings for contributors.]

Contributing

We welcome contributions to this project. If you'd like to help, please follow these steps:

    Fork the repository.

    Create your feature branch (git checkout -b feature/your-feature-name).

    Commit your changes (git commit -m 'Adds a new feature').

    Push to the branch (git push origin feature/your-feature-name).

    Open a pull request and describe your changes in detail.

License

This project is licensed under the MIT License.
