# Pokémon Trainer API

This API manages Pokemon Trainers and their Pokemon teams - developers can create trainers and their pokemon teams. It could be used by developers who want to make app that wants to track trainer info for a game, or maybe their own Pokemon TCG league or Pokemon Video Game league.

## Live API

Swagger documentation: https://pokemon-trainer-api-tachmonitebutler.onrender.com/docs

This API runs on a free hosting plan. If it has been idle, the first request can take about a minute. Changes made on the live site are temporary.

## Technologies

- FastAPI
- SQLite
- Pydantic
- Render (hosting)
- GitHub
- Swagger and Postman (documentation and testing)

## Run It on Your Own Computer

1. Download or clone this repository.
2. Create and activate a virtual environment:

        python -m venv .venv
        .venv\Scripts\activate

   On a Mac, use `python3 -m venv .venv` and `source .venv/bin/activate`.
3. Install the packages:

        pip install -r requirements.txt

4. Start the server:

        python -m uvicorn main:app --reload

5. Open http://127.0.0.1:8000/docs in your browser.

## Endpoints

| Method | Endpoint | What it does |
| --- | --- | --- |
| GET | / | Welcome message |
| GET | /trainers | List all trainers |
| GET | /trainers/{trainer_id} | Get one trainer |
| POST | /trainers | Create a trainer |
| PUT | /trainers/{trainer_id} | Update a trainer |
| DELETE | /trainers/{trainer_id} | Delete a trainer |
| GET | /trainers/{trainer_id}/team | Get a trainer's Pokémon team |
| POST | /trainers/{trainer_id}/team | Add a Pokémon to a team |
| DELETE | /trainers/{trainer_id}/team/{pokemon_id} | Remove a Pokémon from a team |

## Validation Rules

- Trainer name, hometown, and favorite Pokémon cannot be empty.
- Badges cannot be negative.
- A Pokémon's level must be between 1 and 100.
- A Pokémon's name and type cannot be empty.

## Example Request

POST /trainers

        {
          "name": "Ash Ketchum",
          "hometown": "Pallet Town",
          "badges": 8,
          "favorite_pokemon": "Pikachu"
        }

## Author

Tachmonite Butler, App Program Interface (API) Development, Fall 2026