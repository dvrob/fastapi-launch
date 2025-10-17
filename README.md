# FastAPI Launch

A CLI tool to quickly scaffold a FastAPI project with authentication, database migrations, and modern development setup.

## Features

- 🚀 **Quick Setup**: Initialize a complete FastAPI project in seconds
- 🔐 **Authentication**: Built-in JWT authentication system
- 🗄️ **Database**: Async MySQL/PostgreSQL/SQLite support with Alembic migrations
- 🛠️ **Modern Tooling**: Pre-configured with Ruff, Pyright, and UV
- 📚 **Documentation**: Auto-generated API docs with Swagger/OpenAPI
- 🔒 **Security**: Rate limiting, CORS, and security best practices

## Installation

```bash
pip install fastapi-launch
```

## Usage

### Initialize a new project

```bash
fastapi-launch init --name myproject
```

This creates a new FastAPI project in the `myproject` directory with:

- Complete FastAPI application structure
- Authentication system with JWT
- Database models and migrations
- API documentation
- Development tools configuration

### Options

- `--name`: Project folder name (default: `fastapi_app`)
- `--path`: Path where to create the project (default: current directory)

## Project Structure

The generated project includes:

```
myproject/
├── app/
│   ├── main.py              # FastAPI application
│   ├── db/                   # Database configuration
│   ├── lib/                  # Utilities and config
│   └── routers/              # API routes
│       ├── auth/             # Authentication endpoints
│       └── user/             # User management
├── migrations/               # Database migrations
├── pyproject.toml           # Project dependencies
├── run.py                   # Development server
└── README.md                # Project documentation
```

## Next Steps

After creating your project, follow the setup instructions in the generated project's README.md:

1. **Navigate to your project**:

   ```bash
   cd myproject
   ```

2. **Follow the README.md instructions** for:
   - Installing dependencies
   - Setting up environment variables
   - Creating your database
   - Running migrations
   - Starting the development server

The generated project includes a complete README.md with detailed setup instructions specific to your FastAPI project.

## License

MIT License - see [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
