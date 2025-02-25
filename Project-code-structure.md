/
├── .github/workflows/      # CI/CD, including deployment to home server.
├── .pdm/                   # PDM package manager files and virtual environment.
├── docs/
│   ├── api/                # API documentation (like Swagger?).
│   ├── sphinx/             # Generated documentation for the python parts (can be also used instead of wiki).
│   └── project/            # Project setup, architecture, deployment guides?.
├── frontend/
│   ├── src/
│   │   ├── components/     # Reusable UI elements (game buttons, boxes, etc.).
│   │   ├── pages/          # Main game views and screens.
│   │   └── utils/          # Frontend helper functions, checks, logic.
│   ├── static/             # Images, CSS, fonts.
│   └── templates/          # Base HTML templates for Flask.
├── server/
│   ├── api/                # Flask routes and endpoints. player signup. DB communication. TBD - extract server function to sepparate folder?
│   ├── config/
│   │   ├── dev.py          # Development settings (debug mode, local DB).
│   │   └── prod.py         # Production settings (logging, home server DB).
│   └── game_logic/        # Turns + game loop (resolving player actions, calculating score etc.)
├── models/             # Database models (database represenatation in Python, if needed). TBD - maybe move from here.
│   └── player/               
├── database/
│   ├── migrations/         # Database migrations (DB shema - adding tables, modifying columns, ..).
│   └──scripts/            # DB initialization scripts.
│       ├── init_dev.sh     # Dev database setup (shell script)
│       └── init_prod.sh    # Prod database setup (shell script).
│   
├── deployment/
│   ├── docker/
│   │   ├── dev/            # Development Docker settings
│   │   └── prod/           # Production Docker settings for home server
│   └── scripts/            # Additional deployment scripts.
├── tests/
│   ├── api tests/
│   ├── game_logic tests/
│   ├── integration/        # API integration tests.
│   ├── e2e/                # Selenium browser tests.
│   ├──  conftest.py         # pytest configuration.
│   └── database tests/              # Database tests.
├── .env.dev                # Development environment variables.
├── .env.prod               # Production secrets (DB credentials, etc.).
├── docker-compose.dev.yml  # Local development setup.
├── docker-compose.prod.yml # Production deployment config.
├── pyproject.toml          # PDM dependencies and project metadata.
└── README.md               # Project overview, setup instructions.