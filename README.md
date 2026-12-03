# Smart Prices

Smart Prices is an electronic shelf label prototype. A React dashboard lets you edit product names, prices, and discounts. The project includes a FastAPI server and MicroPython code for an ESP32 with an e-paper display.

<p>
  <img width="300" src="https://github.com/user-attachments/assets/8132fddb-6ee9-4102-bdfb-96281b995c54" alt="Smart Prices prototype photo 1" />
  <img width="300" src="https://github.com/user-attachments/assets/2232266c-4453-4fa0-aada-7e42ad3531c8" alt="Smart Prices prototype photo 2" />
</p>

## How it works

1. A user edits a label in the dashboard.
2. The server saves the changes in SQLite and marks the label as pending.
3. The ESP32 client connects over Wi-Fi, fetches a pending update over HTTP, and confirms receipt. The server then marks the label as synced.

The MicroPython display code renders product names, sale prices, and discounts on the e-paper screen. The system design also included a LoRa mesh gateway to relay updates between labels.

## Project layout

| Directory | What it contains |
| --- | --- |
| [`site/frontend/`](site/frontend/) | React and TypeScript dashboard |
| [`site/backend/`](site/backend/) | FastAPI endpoints, SQLite models, and the bundled dashboard |
| [`board/`](board/) | ESP32 Wi-Fi client, e-paper driver and renderer, and sample price data |

## Run the dashboard locally

From the repository root, create a Python virtual environment and install the backend dependencies.

```sh
python3 -m venv .venv
. .venv/bin/activate
pip install -r site/backend/requirements.txt 'bcrypt==4.0.1'
cd site/backend/app
```

Set `ADMIN_USER`, `ADMIN_PASSWORD`, and `GATEWAY_TOKEN` in your environment or in `site/backend/.env`. Then start the server.

```sh
python -m uvicorn main:app
```

Open [the dashboard](http://127.0.0.1:8000) or [the API docs](http://127.0.0.1:8000/docs). The server creates the SQLite database on first launch. Label edits apply to records already in the database.
