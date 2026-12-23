# mass-translate

Translate files in a directory to Traditional Chinese (zh-TW) using an OpenAI-compatible LLM API.

```sh
pip install -r requirements.txt
python translate.py sample --pattern "*.md" --concurrency 2 --delay 1.5
```

Copy `.env.example` to `.env` and configure your own API endpoint, model and key. Do not commit credentials.

Options: `--pattern` (default all files), `--concurrency` (default 1), `--delay` (default 1 second), `--output-folder` (default source folder with `_zh-tw` suffix). Directory structure is preserved.

## License

[MIT License](LICENSE).
