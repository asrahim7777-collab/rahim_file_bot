import os

BOT_TOKEN = os.getenv("BOT_TOKEN", "")
ADMIN_ID = int(os.getenv("ADMIN_ID", "0"))

BOT_USERNAME = os.getenv("BOT_USERNAME", "")

DATABASE_PATH = os.getenv(
    "DATABASE_PATH",
    "files.db"
)

if not BOT_TOKEN:
    raise RuntimeError("BOT_TOKEN is missing")

if not ADMIN_ID:
    raise RuntimeError("ADMIN_ID is missing")

if not BOT_USERNAME:
    raise RuntimeError("BOT_USERNAME is missing")
